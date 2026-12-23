# Prevent Token Reread with every change in Request

Add this to export, or see JSON Config block below:

> export CLAUDE_CODE_ATTRIBUTION_HEADER=0 # From YouTube Video - Kai (Prevent Reread all tokens from prior checkpoint)

### References:
- https://www.turboai.dev/blog/claude-code-attribution-header-guide
- https://youtu.be/KIadIqLawJs?t=907
    - "I Tested 5 Coding Harnesses for Qwen 4 35B So You Don't Have To"
    - See Section Below __"Harness-by-Harness Findings & Fixes"__

--- 

## Video Transcript

I can't provide a verbatim transcript of the video, but here is a detailed, timestamped summary of **"I Tested 5 Coding Harnesses for Qwen 4 35B So You Don't Have To"** by **Kai** ([http://www.youtube.com/watch?v=KIadIqLawJs](http://www.youtube.com/watch?v=KIadIqLawJs)).

---

### Benchmark Noise vs. Real-World Speed

* [[00:00](https://www.youtube.com/watch?v=KIadIqLawJs&t=0)] Comparing five coding harnesses—Claude Code, Codex, Pi, OpenCode, and Qwen Code—on Qwen 4 35B (a mixture-of-experts model with about 3 billion active parameters per token) reveals that **benchmark scores are mostly noise**.
* [[00:31](https://www.youtube.com/watch?v=KIadIqLawJs&t=31)] Rerunning the exact same harness on the same tasks flips **28.3%** of answers between pass and fail, while swapping to a different harness flips **31.4%**. That leaves only a 3.1-point real gap. Because the score gap is so small, the practical metric is **how much GPU time each harness wastes**.
* [[01:49](https://www.youtube.com/watch?v=KIadIqLawJs&t=109)] Four public evaluations (Morgan's Code on a 48GB GPU, the Hugging Face Harness Leaderboard, Fed Rowan's bug-fix test, and a DGX Spark build test) each crowned a different winner.
* [[02:49](https://www.youtube.com/watch?v=KIadIqLawJs&t=169)] Single-run failures heavily skewed results: Claude Code scored zero on a Rust port only because it placed valid code in the wrong directory; OpenCode burned over 300,000 tokens without writing Rust; Pi failed a macOS rebuild because of one syntax error.
* [[04:19](https://www.youtube.com/watch?v=KIadIqLawJs&t=259)] **Sponsor Segment (CodeRabbit):** Explains how CodeRabbit Explain turns massive agent-generated pull requests into structured, layered review workspaces without consuming local GPU time.

### Leaderboard Breakdown & Harness Tax

* [[06:16](https://www.youtube.com/watch?v=KIadIqLawJs&t=376)] On the Hugging Face Harness Leaderboard (87 Terminal Bench 2.1 tasks and 111 DeepSWE tasks, 3 attempts each), Claude Code (59.8%), Qwen Code, and Codex (56.9%) are statistically tied for first once error bars are accounted for, with 16 of 20 tested harnesses falling inside the leader's noise.
* [[07:49](https://www.youtube.com/watch?v=KIadIqLawJs&t=469)] Rankings from older models do not carry over to Qwen 4 (rank correlation was just 0.05).
* [[08:24](https://www.youtube.com/watch?v=KIadIqLawJs&t=504)] A harness wraps the model with a system prompt, tool definitions, execution loops, and summarization rules. Because models have no memory between calls, the harness resends the full conversation on every turn.
* [[09:20](https://www.youtube.com/watch?v=KIadIqLawJs&t=560)] Citing UC Berkeley SkyLab's *Harness Tax* paper, the median harness spent 1.33x (and worst case 5.1x) more than the cheapest one. Claude Code's opening message sends **25,336 tokens** (19 tool definitions), whereas Pi sends **2,553 tokens**.

### Local GPU Physics: Prefill, Decode & KV Cache

* [[10:18](https://www.youtube.com/watch?v=KIadIqLawJs&t=618)] On an **RTX 3060 (12GB VRAM)**, Qwen 4 35B reads (prefills) at ~775 tokens/sec and writes (decodes) at ~66 tokens/sec. With agents reading roughly 94 tokens for every 1 token written, an uncached setup spends ~8x longer reading than writing.
* [[11:35](https://www.youtube.com/watch?v=KIadIqLawJs&t=695)] **KV caching** avoids rereading identical prompt prefixes, but Qwen 4 uses Gated Delta layers (30 of 40 layers) that keep a running state rather than full attention history. `llama.cpp` handles this with checkpoints every 8,192 tokens—meaning any change at the very start of the prompt forces a full reread.

### Harness-by-Harness Findings & Fixes

* **Claude Code** [[12:56](https://www.youtube.com/watch?v=KIadIqLawJs&t=776)]: Inserts an attribution line with a changing version/hash at the top of the system prompt, breaking prompt caching on every local turn. On an RTX 3060, a 30-step task takes ~46 minutes broken vs. ~9 minutes fixed (a 5x slowdown).
* *Fixes:* Set the attribution header environment variable to `0`, use the `--bare` flag if desired, and set `max context tokens` to match your local server instead of the 1M-token default. Even fixed, it remains the slowest in model time (22.8 min/task vs. Pi's 8.8 min).


* **Codex CLI** [[15:50](https://www.youtube.com/watch?v=KIadIqLawJs&t=950)]: Strong on Terminal Bench (69%) and fastest in agent time (15.2 min/task), but weak on DeepSWE repo-scale bug fixing (44.7%). It requires the `/v1/responses` API (`wire_api = "responses"`), assumes a 272K context window, **truncates command output at 10,000 bytes**, and drops its `apply_patch` tool for unknown models.
* **Pi Coding Agent** [[17:31](https://www.youtube.com/watch?v=KIadIqLawJs&t=1051)]: Minimalist (4 default tools, 2,553-token opener, ~3.3s prefill on a 3060). Cheapest and fastest overall (8.8 min/task), but trails on score because it imposes a **hidden 16,384-token cap** on unknown models, cutting off Qwen 4's long reasoning chains.
* *Fix:* Explicitly set `max_tokens` in Pi's `models.json`.


* **Qwen Code** [[19:26](https://www.youtube.com/watch?v=KIadIqLawJs&t=1166)]: The Qwen team's fork of Gemini CLI. Tied for first on score (59.8%), cheapest per solved task among the leaders, and the **most consistent** across all public tests. It runs a quick safety check before risky tool calls and is recommended to run on **Node 22**.
* **OpenCode** [[20:43](https://www.youtube.com/watch?v=KIadIqLawJs&t=1243)]: Mixed results—won Fed Rowan's bug-fix test, but trailed the leaders on the leaderboard (57.2%) and looped heavily on the Rust port.
* *Fix:* Turn on **interleaved reasoning** so the harness preserves Qwen 4's chain of thought between steps rather than discarding it.



### Key Configuration Traps

* **Effort Levels** [[21:56](https://www.youtube.com/watch?v=KIadIqLawJs&t=1316)]: Qwen 4 supports `xhigh`, `high`, `low`, and `off` (no `medium`). Lowering effort to `low` or `off` often backfires—it increases turn counts dramatically and takes longer overall (or loops). **Set effort to `high`.**
* **Temperature** [[23:27](https://www.youtube.com/watch?v=KIadIqLawJs&t=1407)]: Low temperatures (like 0.2) caused 8x more runaway loops/timeouts than Qwen 4's recommended **temperature of 1.0**.
* **Context Compaction** [[24:02](https://www.youtube.com/watch?v=KIadIqLawJs&t=1442)]: Compaction summarizes long threads, triggering a fresh, uncached read. Misconfigured headroom can cause constant compaction loops (e.g., 72% of attempt time spent compacting). Each harness triggers compaction differently, so match your configured context window to your actual server limit.

### Hardware Scaling & Final Verdict

* [[25:50](https://www.youtube.com/watch?v=KIadIqLawJs&t=1550)] Faster GPUs (like an RTX 3090 reading at ~3,000 tokens/sec) reduce the prefill penalty of broken caching, shifting the bottleneck to effort level and output tokens. Cloud API users pay far less for cached reads, so they can simply choose based on leaderboard score or existing workflow habits.
* [[27:15](https://www.youtube.com/watch?v=KIadIqLawJs&t=1635)] **Best overall pick for local Qwen 4 35B:** **Qwen Code** (tied for top score, cheapest among leaders, most reliable).
* [[27:34](https://www.youtube.com/watch?v=KIadIqLawJs&t=1654)] **Best exception for 12GB cards (e.g., RTX 3060):** **Pi**, because its tiny opening prompt and cheap compaction save significant minutes once `max_tokens` is fixed in `models.json`.


--- 

> Show me the exact configuration changes mentioned in the video for Qwen Code, Pi, and Claude Code.

Here are the exact configuration changes mentioned in the video for **Qwen Code**, **Pi**, and **Claude Code** when running **Qwen 4 35B** locally.

### Universal Baseline (All 5 Harnesses)

Before applying harness-specific tweaks, the video recommends setting these three parameters across the board:

* **Effort:** `high` (Qwen 4 supports `xhigh`, `high`, `low`, and `off`—there is no `medium`, and `llama.cpp` throws an HTTP 400 on unrecognized levels).
* **Temperature:** `1.0` (lower temperatures like `0.2` cause 8x more runaway loops).
* **Context Limit:** Match whatever context window your local server actually runs.

---

### 1. Claude Code

Add these environment variables to your `~/.claude/settings.json` file under the `"env"` block:

```json
{
  "env": {
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0",
    "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "262144"
  }
}

```

* **`CLAUDE_CODE_ATTRIBUTION_HEADER: "0"`**: Strips the dynamic version/hash line from the top of the system prompt. Without this, every turn misses the KV cache on `llama.cpp`, forcing a full reread (turning a ~9-minute task into ~46 minutes on an RTX 3060).
* **`CLAUDE_CODE_MAX_CONTEXT_TOKENS`**: Overrides Claude Code's 1M-token default so context compaction triggers before hitting your local server's actual limit. (Replace `"262144"` with your server's configured context window.)
* **`--bare` flag**: Mentioned alongside Unsloth's local guide as an optional flag to further trim the opening prompt overhead.

### 2. Pi Coding Agent

Edit your `~/.pi/agent/models.json` file and explicitly set **`maxTokens`** for your Qwen 4 model entry:

```json
{
  "maxTokens": 65536
}

```

* **Why:** Because custom/local Qwen 4 endpoints can sit outside Pi's built-in catalog, Pi silently applies a hidden **16,384-token** output cap. Raising `maxTokens` prevents Qwen 4's long reasoning chains from getting cut off mid-thought (which caused 17 of 89 Terminal Bench failures in Hugging Face's test).

### 3. Qwen Code

* **Runtime requirement:** Run it on **Node 22**.
* **No other overrides needed:** The video didn't specify any JSON/env-var fixes for Qwen Code—it is already tuned for Qwen 4 out of the box (though note that its default safety mode adds a quick second-pass classifier check before risky tool calls).