<style>
code {
  white-space: pre-wrap !important;
  word-break: break-word;
}
</style>

## Complete Local Phonon Setup in Python with a Custom Voice

### 1. Install the package

```bash
python -m pip install ptts
```

No PyTorch required — the `ptts` package wraps a native Rust runtime.

### 2. Obtain your custom voice file (`.safetensors`)

You already have a custom voice, so it's one of these:

- **From Gradium Studio:** Open your voice → ⋮ menu → **Download for Phonon** → save as e.g. `my-voice.safetensors`.
- **Via script (if you cloned via API):**
  ```bash
  export GRADIUM_API_KEY=...
  uv run scripts/download-voice.py VOICE_ID -o my-voice.safetensors
  ```

### 3. Python script — register and use the voice

```python
import ptts

# Initialize TTS (downloads model on first use, ~65 MB)
tts = ptts.TTS(lang="en")

# Register your custom voice file
tts.add_voice("MyVoice", "my-voice.safetensors")

# Generate speech
tts.save("output.wav", "Hello, this is my custom voice running locally.", voice="MyVoice")
```

### 4. (Optional) Streaming

```python
with tts.stream("This starts playing immediately while the rest generates.", voice="MyVoice") as audio:
    for pcm in audio:
        # pcm is float32 at audio.sample_rate (24 kHz)
        play_chunk(pcm)  # feed to your audio output
```

### Key notes

| Detail | Value |
|---|---|
| Default model | `hf://gradium/phonon-31m-en` (~65 MB, Apache 2.0) |
| Sample rate | 24 kHz |
| Voice file format | `.safetensors` (speaker latent tensor) |
| Works with any checkpoint | Yes — your voice file is model-agnostic |
| Fully offline after download | Yes |

If you want a specific model (e.g. the 40M multilingual one), pass it explicitly:

```python
tts = ptts.TTS("hf://gradium/phonon-40m-en", lang="en", quant="q8")
```

That's the entire local pipeline — no cloud calls at inference time.

---

> can I use uv to install ptts?

Yes — `ptts` is on PyPI and `uv` works with it directly. Two options:

**Quick one-off (no install, isolated env):**
```bash
uvx ptts --lang en "Hello world" -o out.wav
```

**Add to your project** (records in `pyproject.toml` + `uv.lock`):
```bash
uv add ptts
```

Then your Python script works the same as before:

```python
import ptts
tts = ptts.TTS(lang="en")
tts.add_voice("MyVoice", "my-voice.safetensors")
tts.save("output.wav", "Hello from my custom voice.", voice="MyVoice")
```

`uv` handles the dependency resolution and environment for you — no separate `pip` step needed.

--- 

> How do I play a voice without saving to file?

Use `sounddevice` to play directly from memory — no file ever touches disk:

```bash
uv add sounddevice soundfile numpy
```

**Option A: Stream and play in real-time (zero file I/O)**

```python
import ptts
import sounddevice as sd
import numpy as np

tts = ptts.TTS(lang="en")
tts.add_voice("MyVoice", "my-voice.safetensors")

with tts.stream("Hello, this plays directly without saving.", voice="MyVoice") as audio:
    chunks = []
    for pcm in audio:
        chunks.append(pcm)
        # For truly low-latency streaming, feed each chunk to an sd.OutputStream
    data = np.concatenate(chunks)
    sd.play(data, audio.sample_rate)
    sd.wait()
```

**Option B: Generate to a BytesIO buffer, then play**

```python
import ptts
import io
import sounddevice as sd
import soundfile as sf
import numpy as np

tts = ptts.TTS(lang="en")
tts.add_voice("MyVoice", "my-voice.safetensors")

buf = io.BytesIO()
tts.save(buf, "Hello from memory.", voice="MyVoice")
buf.seek(0)

data, fs = sf.read(buf, dtype="float32")
sd.play(data, fs)
sd.wait()
```

**Option C: True low-latency streaming (play while generating)**


```python
import ptts
import sounddevice as sd
import numpy as np

tts = ptts.TTS(lang="en")
tts.add_voice("MyVoice", "my-voice.safetensors")

with tts.stream("This starts playing before it finishes generating.", voice="MyVoice") as audio:
    with sd.OutputStream(samplerate=audio.sample_rate, channels=1, dtype="float32") as stream:
        for pcm in audio:
            stream.write(pcm.reshape(-1, 1))
    sd.wait()
```


Option C is the best for interactive use — you hear audio almost instantly while the rest is still being synthesized.

