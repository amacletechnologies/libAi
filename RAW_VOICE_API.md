# Raw Voice Pipeline API (public)

Live speech-to-speech API with **empty defaults**: no system prompt, persona, language/script rule, or identity is injected. Every LLM setting is supplied by the caller, matching the raw LLM API at `/v1/llm/chat/completions`.

Pipeline:

`binary PCM16 audio -> explicit final trigger -> STT (IndicConformer 600M) -> LLM (Qwen, streamed sentence-by-sentence) -> TTS (Mithi v2 Flash, streamed audio) -> WebSocket audio frames`

- Public: no API key or cookie required (CORS enabled).
- `GET /v1/voice` returns the live contract and an example start config.
- `WS /v1/voice/live` carries both audio in and text/audio out.
- `GET /v1/voice/status` reports STT/TTS readiness.

## Connection flow

1. Connect to `wss://spbooks.zunoproperties.com/v1/voice/live` (or `ws://127.0.0.1:18000/v1/voice/live` locally).
2. Send a JSON `start` config. Server replies `ready`.
3. Send binary **mono PCM16** frames at `input_sample_rate` (default `16000` Hz, little-endian signed 16-bit). Do not send WAV/WebM/Ogg containers.
4. Send `{"type":"final"}` when the speaker stops. This is the only processing trigger when `idle_timeout_ms=0` (default); no VAD auto-cuts the mic. If `idle_timeout_ms>0`, silence for that many ms triggers final automatically.
5. Server streams back:
   - `{"type":"transcript_final","turn_id":...,"text":...,"stt_ms":...}` after STT;
   - `{"type":"llm_sentence","turn_id":...,"text":...,"first_token_ms":...}` for each LLM sentence/phrase;
   - `{"type":"audio_start","turn_id":...,"format":...,"sample_rate":16000,"stt_ms":...,"llm_ms":...,"first_token_ms":...}` before the first audio frame;
   - binary audio frames (see formats below);
   - `{"type":"done","turn_id":...,"reason":"completed","transcript":...,"assistant_text":...,"stt_ms":...,"llm_ms":...,"first_token_ms":...,"first_audio_ms":...,"audio_frames":...,"audio_bytes":...}`.
   - Errors arrive as `{"type":"error","detail":...}`; silent finals emit `no_speech`.
6. The same socket supports multiple turns. Send another `start` message between turns to change config.

### Start config fields

| Field | Default | Description |
| --- | --- | --- |
| `type` | `"start"` | Message type |
| `input_sample_rate` | `16000` | Input PCM16 sample rate, 8000–48000 Hz |
| `lang` | `"hi"` | STT/TTS language code |
| `voice` | `"ahana"` | Mithi TTS voice |
| `response_format` | `"pcm16"` | `"pcm16"` or `"wav"` |
| `output_codec` | `null` | `"opus"` for one 20 ms Opus packet per binary frame (16 kHz mono, ready for WebAudio `AudioDecoder` / Opus playback) |
| `system` | `null` | System prompt (inserted before `messages`) |
| `messages` | `[]` | Optional conversation history; last user content is the final STT transcript |
| `llm` | `{}` | All `/v1/llm/chat/completions` LLM fields: `system`, `messages`, `max_tokens`, `temperature`, `top_p`, `top_k`, `min_p`, `typical_p`, `seed`, `stop`, `repeat_penalty`, `presence_penalty`, `frequency_penalty`, `mirostat`, `samplers`, `logit_bias`, `tools`, `tool_choice`, etc. `max_tokens: null` means the prompt/model decides. |
| `idle_timeout_ms` | `0` | `0` = manual `final` only; `>0` = auto-final after silence |
| `max_audio_seconds` | `60` | Maximum buffered audio per turn (1–300) |

### Audio output framing

- `output_codec: "opus"`: each binary WebSocket message is one independent 20 ms Opus packet at 16 kHz mono (~16 kbps). No container header.
- `response_format: "pcm16"`: raw 16 kHz mono little-endian PCM16 chunks.
- `response_format: "wav"`: first binary message is a 44-byte streaming WAV header, followed by raw PCM16 chunks.

## Example (Python)

```python
import asyncio, json, wave, websockets

async def main():
    with wave.open("input.wav", "rb") as w:
        pcm = w.readframes(w.getnframes())  # 16 kHz mono PCM16

    async with websockets.connect("wss://spbooks.zunoproperties.com/v1/voice/live", max_size=None) as ws:
        await ws.send(json.dumps({
            "type": "start",
            "input_sample_rate": 16000,
            "lang": "hi",
            "voice": "ahana",
            "output_codec": "opus",
            "idle_timeout_ms": 0,
            "system": "You are a helpful assistant.",
            "llm": {"temperature": 0.7, "top_p": 0.9, "max_tokens": None},
        }))
        print(json.loads(await ws.recv()))  # ready

        for i in range(0, len(pcm), 3200):
            await ws.send(pcm[i:i + 3200])
        await ws.send(json.dumps({"type": "final"}))

        audio = bytearray()
        while True:
            event = await ws.recv()
            if isinstance(event, bytes):
                audio.extend(event)          # Opus packets or PCM16 frames
                continue
            msg = json.loads(event)
            if msg["type"] == "llm_sentence":
                print("LLM:", msg["text"])
            elif msg["type"] == "done":
                print("DONE:", msg)
                break

asyncio.run(main())
```

## Browser microphone capture (WebAudio)

Capture with `AudioContext` + `ScriptProcessorNode` (or `AudioWorklet`), downsample to 16 kHz mono, and convert Float32 samples to little-endian PCM16 (`Int16Array`) before sending each chunk as a binary WebSocket frame. On mic stop, send `{"type":"final"}`. For `output_codec: "opus"`, decode 20 ms Opus packets via `AudioDecoder` (WebCodecs) or a WASM Opus decoder and play through `AudioContext`; for `pcm16`, wrap incoming chunks in a `AudioBuffer` at 16 kHz.
