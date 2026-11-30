# M1 MAX (and M2) Run GGUF only


> My local LLM Gemma4:31b I dont have MLX model
> But when I run 'ollama ps` when calling gemma4 from a remote client I see the following output
```
NAME          ID              SIZE     PROCESSOR    CONTEXT    RUNNER    UNTIL
gemma4:31b    92808281a855    22 GB    100% GPU     65536      mlx       29 minutes from now
```

> Why does it show runner == 'mlx'?


--- 
My local LLM Gemma4:31b I dont have MLX model
But when I run 'ollama ps` when calling gemma4 from a remote client I see the following output

NAME          ID              SIZE     PROCESSOR    CONTEXT    RUNNER    UNTIL
gemma4:31b    92808281a855    22 GB    100% GPU     65536      mlx       29 minutes from now

Seeing `mlx` under the **RUNNER** column in `ollama ps`—even though you did not explicitly pull an `-mlx` tag or select MLX from your remote client—comes down to how modern Ollama selects execution engines on the host machine.

### 1. Ollama Automatically Selects the MLX Runner on Apple Silicon

Even when you pull a standard tag like `gemma4:31b` rather than a dedicated `-mlx` suffix, Ollama's model library publishes multi-variant manifests for supported architectures (including `gemma4`). Beginning with Ollama's MLX support—and made the default on Apple Silicon (`macOS` ARM64) in **Ollama v0.40**—the runtime automatically prefers Apple's **MLX** engine (`safetensors`) over `llama.cpp` (`GGUF`) whenever the host hardware and model architecture support it. That is why you do not need to have separately sought out an "MLX model" by name: Ollama itself picks and runs the MLX variant on Apple Silicon to take advantage of unified memory and GPU acceleration.

### 2. The Runner Is Chosen by the Host Server, Not the Remote Client

When a remote client sends a request to your Ollama instance, the client only communicates over the Ollama API—it does not dictate which backend engine runs on the server. Your `ollama ps` output reflects the **host machine** serving `gemma4:31b` (using **100% GPU** on Apple Silicon with a **65536** context window and **22 GB** footprint). The request simply wakes up or keeps warm the model on the host server, and `ollama ps` reports whichever runner that server host loaded to serve it.

---

In short, `RUNNER == mlx` is expected behavior when a supported model like `gemma4:31b` is served by an Apple Silicon Ollama host running a version that defaults to MLX. You didn't misconfigure your remote client or accidentally install a separate MLX app; the Ollama server on the Mac is simply using its built-in MLX runner under the hood.


--- 

> How can I force Ollama gemma4 to run only GGUF llama.cpp?
> M1 MAX doesn't support MLX very well

To force Ollama on your Mac to run using the **`llama.cpp`** (Metal GGUF) backend instead of the auto-selected **MLX** backend, you can override Ollama's default engine selection using environment variables on the host machine.

---

### Option 1: Disable MLX via Environment Variable (Recommended)

Ollama provides environment flags to control backend engine routing. Setting **`OLLAMA_MLX=0`** (or setting **`OLLAMA_LLAMACPP=1`** on newer builds) forces Ollama to route inference through `llama.cpp` using Apple's Metal runtime.

#### If running `ollama serve` directly in Terminal:

Stop your running instance (Press `Ctrl+C`) and start the host process with the override flag:

```bash
OLLAMA_MLX=0 OLLAMA_LLAMACPP=1 ollama serve

```

#### If running Ollama as a macOS LaunchAgent / Service:

Set the environment variable globally in your environment or update the plist configuration:

1. **Temporary override:**
```bash
launchctl stop com.ollama.ollama
OLLAMA_MLX=0 OLLAMA_LLAMACPP=1 ollama serve

```


2. **Persistent override via launchd configuration:**
Add the following snippet inside your launchd plist file (`~/Library/LaunchAgents/com.ollama.ollama.plist`):
```xml
<key>EnvironmentVariables</key>
<dict>
    <key>OLLAMA_MLX</key>
    <string>0</string>
    <key>OLLAMA_LLAMACPP</key>
    <string>1</string>
</dict>

```



---

### Option 2: Explicitly Point to a Local GGUF File

Ollama's hybrid architecture checks model manifests to decide whether to launch MLX or `llama.cpp`. When you pull a standard model tag, Ollama defaults to MLX on Apple Silicon for supported architectures.

You can bypass the auto-selection by creating an explicit **GGUF Modelfile**:

1. Download your preferred `gemma4:31b` GGUF file directly (e.g., from Hugging Face).
2. Create a local `Modelfile`:
```dockerfile
FROM ./gemma4-31b-q4_k_m.gguf

```


3. Build and load the custom target:
```bash
ollama create gemma4-gguf -f Modelfile

```



Because explicit single-file GGUF definitions lack MLX weights, Ollama will automatically fall back to the native `llama.cpp` Metal backend.

---

### Verification

After making the change, trigger a request from your remote client and inspect the runner on your host Mac:

```bash
ollama ps

```

* **Expected Output:**
```text
NAME          ID              SIZE     PROCESSOR    CONTEXT    RUNNER      UNTIL
gemma4:31b    92808281a855    22 GB    100% GPU     65536      llamacpp    29 minutes from now

```



Once verified, `RUNNER` should reflect **`llamacpp`** (or `metal`), utilizing unified GPU acceleration through `llama.cpp`.

--- 

> My computer already has `~/Library/LaunchAgents/com.ollama.env.plist`



Since you already have a custom launch environment plist (`com.ollama.env.plist`) managing your host variables, you can inject the environment overrides directly into that file rather than creating a new one or modifying the main Ollama service plist.

Here are the two ways to apply the fix:

### Method 1: Edit `com.ollama.env.plist` Directly

Open `~/Library/LaunchAgents/com.ollama.env.plist` in your editor and ensure `OLLAMA_MLX` is set to `0` and `OLLAMA_LLAMACPP` is set to `1` inside your `<dict>` block under `EnvironmentVariables`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.ollama.env</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>OLLAMA_MLX</key>
        <string>0</string>
        <key>OLLAMA_LLAMACPP</key>
        <string>1</string>
        <!-- Keep your existing environment key-value pairs below -->
    </dict>
</dict>
</plist>

```

---

### Method 2: Reload the Agent via Terminal

After updating the plist file, run the following commands in your terminal to unload the existing agent, reload the new configuration, and restart Ollama:

1. **Unload the Launch Agent:** Terminal.
Unregister the existing plist configuration so `launchd` clears the cached environment flags.

```bash
launchctl unload ~/Library/LaunchAgents/com.ollama.env.plist

```

*Verification:* Running `launchctl list | grep ollama.env` yields no output.


2. **Load the Updated Plist:** Terminal.
Load the modified plist back into `launchd`.

```bash
launchctl load ~/Library/LaunchAgents/com.ollama.env.plist

```

*Verification:* `launchctl list | grep ollama.env` shows the agent loaded with exit code `0`.


3. **Restart Ollama Service:** Terminal.
Restart the core Ollama process or GUI app to inherit the newly loaded system environment parameters.

```bash
pkill ollama && open -a Ollama

```

*Verification:* Run `ollama ps` after triggering your remote `gemma4` client call. The `RUNNER` column will display **`llamacpp`** (or `metal`) instead of `mlx`.