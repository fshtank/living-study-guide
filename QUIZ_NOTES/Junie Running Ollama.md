# Junie running Ollama

**JetBrains Junie** fully supports local models through two primary methods: **Junie Local** and **Custom LLM integration**.

**Junie Local** is an integrated, one-command solution that runs a tuned coding agent entirely on-device with no external data transmission. It is available for:
*   **macOS**: Requires Apple Silicon (M4/M5) with 64 GB RAM; uses the **Qwen3.6-27B** or **Qwen3.8-3.6-27B-blend** models via the `junie-mlx-vlm` engine.
*   **Windows**: Requires NVIDIA RTX GPUs (Ampere or newer) with at least 24 GB VRAM; uses the same model variants via the `junie-mlx-vlm` engine.

**Custom LLM Integration** allows Junie CLI to connect to any local provider supporting the OpenAI-compatible API (e.g., **Ollama**, **LM Studio**, or **LiteLLM**). Users can configure these via interactive setup or custom JSON profiles to select specific local models for their workflows.

*   **Offline Capability**: Both methods allow fully offline operation after the initial model download, ensuring prompts and source code never leave the machine.
*   **IDE Plugin Limitation**: Local model selection and custom provider connections are currently supported in **Junie CLI** but are not available in the standard Junie IDE plugin chat.

--- 

## Setting Up Ollama with Junie CLI

**Prerequisites:** Ollama installed and running (default: `http://localhost:11434`), with at least one model pulled (e.g., `ollama pull qwen3-coder:latest`).

### Method 1: Interactive Setup (Recommended)

1. In an active Junie session, run `/account` (or select **Use custom models and endpoints (LiteLLM, Ollama, LM Studio)** on the welcome screen).
2. Open **Custom models and endpoints**.
3. Select **Ollama**.
4. Confirm or edit the Base URL — default is `http://localhost:11434`. Enter host and port only (do **not** append a path).

Junie probes `<baseUrl>/v1/models` to discover your models automatically.

Then run `/model` and pick your Ollama model from the list.

### Method 2: JSON Profile

Create a file at `~/.junie/models/local-ollama.json` (user scope) or `.junie/models/local-ollama.json` (project scope):

```json
{
  "baseUrl": "http://localhost:11434/v1/chat/completions",
  "id": "qwen3-coder:latest",
  "apiType": "OpenAICompletion",
  "fasterModel": {
    "id": "qwen2.5-coder:1.5b"
  }
}
```

> **Key difference:** In a JSON profile, `baseUrl` must be the **full endpoint URL** (include `/v1/chat/completions`). In the interactive flow, you provide only the base URL and Junie appends the path.

Select it with:
```bash
junie --model custom:local-ollama
```
or `/model` in the TUI (appears under the **Custom** tab).

### Notes

- `apiType` must be `"OpenAICompletion"` — Ollama implements the Chat Completions API, not the Responses API.
- The `fasterModel` field lets you specify a smaller model for quick lookups while the primary handles complex tasks.
- This is **Junie CLI only** — the IDE plugin does not support Ollama or local model selection.


--- 

The setup I described is documented in two official JetBrains pages:

1. **Ollama provider guide** — the dedicated page covering both the interactive and JSON profile methods, prerequisites, and the `apiType` / `baseUrl` distinction:
   [junie.jetbrains.com/docs/custom-llm-ollama.html](https://junie.jetbrains.com/docs/custom-llm-ollama.html)

2. **Custom LLM models (general)** — the broader reference for JSON profile structure, file locations (`$JUNIE_HOME/models/*.json` vs `.junie/models/*.json`), all supported parameters, and the `custom:` prefix syntax:
   [junie.jetbrains.com/docs/custom-llm-models.html](https://junie.jetbrains.com/docs/custom-llm-models.html)

The Ollama page is the one to bookmark for day-to-day use; the Custom LLMs page is where you'll find details on `extraHeaders`, `extraBody`, `temperature`, `maxContextLength`, and the other advanced profile fields.

