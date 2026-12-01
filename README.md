## **1. Create the model directory**

```
mkdir -p /mnt/HDD/AI/models/Qwen3.8-27B
cd /mnt/HDD/AI/models/Qwen3.8-27B
```

Check available storage:

```
df -h /mnt/HDD
```

## **2. Download Q4_K_M**

Copy and execute this entire command:

```
curl -L -C - \
  -o Qwen3.8-27B-Q4_K_M.gguf \
  "https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF/resolve/main/Qwen3.8-27B-TurboFCFusion-735-882-Here-Uncen-NEO-CODER-MAX-Q4_K_M.gguf"
```

The `-C -` option allows you to resume an interrupted download using the same command.

Source: [Hugging Face – Q4_K_M file](https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF/blob/main/Qwen3.8-27B-TurboFCFusion-735-882-Here-Uncen-NEO-CODER-MAX-Q4_K_M.gguf?utm_source=chatgpt.com)

## **3. Verify the downloaded file**

```
ls -lh /mnt/HDD/AI/models/Qwen3.8-27B/
```

You should see:

```
Qwen3.8-27B-Q4_K_M.gguf
```

## **4. Import it into Ollama**

Once downloaded, create a Modelfile:

```
cd /mnt/HDD/AI/models/Qwen3.8-27B

nano Modelfile
```

Paste:

```
FROM /mnt/HDD/AI/models/Qwen3.8-27B/Qwen3.8-27B-Q4_K_M.gguf

RENDERER qwen3.5
PARSER qwen3.5

PARAMETER num_ctx 32768
```

Save with `Ctrl+O`, Enter, then `Ctrl+X`.

Create the Ollama model:

```
ollama create qwen38-coder -f Modelfile
```

Check that tool support is enabled:

```
ollama show qwen38-coder
```

`Capabilities` must list `completion`, `tools`, and `thinking`. If `tools` is missing, see section 5.

Run it:

```
ollama run qwen38-coder
```

**Note:** Ollama normally creates its own managed model copy, so importing this way may use additional disk space. The original GGUF remains in `/mnt/HDD/AI/models/Qwen3.8-27B`.

## **5. Fix: "does not support tools" in OpenCode** (2026-12-01, Ollama 0.21.0)

**Error:**

```
registry.ollama.ai/library/qwen38-coder:latest does not support tools
```

**Cause:** the original Modelfile had only `FROM` and `num_ctx`. Ollama used the bare template `{{ .Prompt }}` and listed only the `completion` capability.

**Fix:**

1. Back up the old Modelfile:

   ```
   cd /mnt/HDD/AI/models/Qwen3.8-27B
   cp Modelfile Modelfile.bak
   ```

2. Change the Modelfile to the version in section 4:
   - `RENDERER qwen3.5` formats messages and tool definitions for the model.
   - `PARSER qwen3.5` parses its tool calls and thinking. The installed `qwen3.6:27b` uses the same pair, and the GGUF's own chat template has the same tool-call format.
   - `num_ctx` goes from 8192 to 32768, to leave room for OpenCode's system prompt and tool definitions.

3. Rebuild under the same name (no new download needed):

   ```
   cd /mnt/HDD/AI/models/Qwen3.8-27B
   ollama create qwen38-coder -f Modelfile
   ```

4. Test in OpenCode, from a directory containing a `note.txt`:

   ```
   opencode run -m ollama/qwen38-coder "Read note.txt with the read tool and tell me what it says."
   ```

   If an open session still shows the old error, restart OpenCode.

**Verified:** a tool call and its follow-up answer worked through Ollama's API, and OpenCode read a test file and answered correctly (about 3 minutes).

**Limitations:** this import has no vision. Don't rely on Ollama's `qwen3.5` renderer to apply this model's low/xhigh reasoning-effort instructions.

## **6. Speed notes**

Measured on the RTX A4000 (16 GB) and i5-13400, with a 2,562-token prompt and 60 output tokens, one run each, while the CPU job below was running:

| Model (32K context) | On GPU | Reading prompt | Writing reply |
|---|---|---|---|
| `qwen38-coder` | 51% | 233 tok/s | 2.5 tok/s |
| `qwen3.5:latest` | 100% | 1,639 tok/s | 49.8 tok/s |

- `qwen38-coder` needs about 24 GB at 32K context, so roughly half runs on the CPU. At 8K it was still 45% on CPU.
- Seven `monte_carlo_scenarios_robust.py` workers were each using a full CPU core. Their effect on speed was not measured separately.

Options (**none applied yet**):

- Use `ollama/qwen3.5:latest` for everyday work (faster, but less capable).
- Try a smaller Q3 quant of the 27B (some quality loss, may still not fit fully).
- Lower the CPU job's priority without stopping it (raising it back may need `sudo`):

  ```
  pgrep -f monte_carlo_scenarios_robust.py | xargs renice -n 19 -p
  ```

- Turn off thinking for simple tasks, to generate fewer tokens.

## **Your resulting directory**

```
/mnt/HDD/AI/
├── opencode/
├── models/
│   └── Qwen3.8-27B/
│       ├── Qwen3.8-27B-Q4_K_M.gguf
│       ├── Modelfile
│       └── Modelfile.bak
└── projects/
```

**OpenCode now works with the locally running Qwen3.8 model** (`ollama/qwen38-coder`), so it can inspect, edit, debug, and execute code in your research projects.
