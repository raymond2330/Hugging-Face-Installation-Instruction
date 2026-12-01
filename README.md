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

## **7. Use the model from another device**

One PC (the **server**) runs Ollama and the model. Other devices (the **clients**) connect to it. The server's GPU sets the speed. OpenCode still reads and edits files on the client.

| | Current setup |
|---|---|
| Server | `node3`, Tailscale `100.94.80.20`, LAN `192.168.252.193`, Ollama 0.23.2 |
| Client | This ThinkStation P3, Tailscale `100.107.69.52`, LAN `192.168.252.116` |

Prefer the Tailscale address: it is encrypted and also works away from home. The LAN address is unencrypted. Ignore `172.17.0.1` (Docker's internal address).

### **7.1 Server setup** (Linux with systemd; already reachable on node3)

1. Install Ollama, and Tailscale if you use it. Copy over the GGUF and `Modelfile`, then change `FROM` to the GGUF's new path.

2. Build and check the model:

   ```
   ollama create qwen38-coder -f Modelfile
   ollama show qwen38-coder
   ```

3. Allow network access. Run `sudo systemctl edit ollama` and add **one** of these:

   ```
   [Service]
   Environment="OLLAMA_HOST=0.0.0.0:11434"
   ```

   This listens on every network. To listen on Tailscale only (safer), use the server's Tailscale IP:

   ```
   [Service]
   Environment="OLLAMA_HOST=100.94.80.20:11434"
   ```

   With Tailscale only, `ollama` commands on the server also need `OLLAMA_HOST=100.94.80.20:11434`, and Ollama may fail to start at boot until Tailscale is up.

4. Restart and find the addresses:

   ```
   sudo systemctl restart ollama
   hostname -I
   tailscale ip -4
   ```

### **7.2 Security**

Ollama has no password by default: any device that can reach the port may use or delete models. **Never forward port 11434 on the router.**

If listening on `0.0.0.0` with `ufw`, allow only known clients:

```
sudo ufw allow from <CLIENT_IP> to any port 11434 proto tcp
sudo ufw status
```

`ufw` must be active, with no broader rule for 11434. Over SSH, allow SSH before enabling it. Tailscale may add its own firewall rules that bypass `ufw`, so restrict Tailscale devices with Tailscale access controls.

### **7.3 Add a Linux client**

1. For the Tailscale address, install Tailscale and join the same network:

   ```
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```

2. Test the connection (should list `qwen38-coder`):

   ```
   curl http://100.94.80.20:11434/api/tags
   ```

3. Configure OpenCode. Install it on the client, then put this in `~/.config/opencode/opencode.json` (if the file exists, merge in the `provider` entry):

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "provider": {
       "ollama-node3": {
         "npm": "@ai-sdk/openai-compatible",
         "name": "Ollama (node3)",
         "options": { "baseURL": "http://100.94.80.20:11434/v1" },
         "models": {
           "qwen38-coder": {
             "name": "Qwen3.8 27B (node3)",
             "tool_call": true,
             "limit": { "context": 32768, "output": 8192 }
           }
         }
       }
     }
   }
   ```

4. Restart OpenCode and select `ollama-node3/qwen38-coder`, or run:

   ```
   opencode run -m ollama-node3/qwen38-coder "your prompt"
   ```

   On this ThinkStation, `ollama/qwen38-coder` is the slow local copy.

5. Optional terminal shortcut (needs Ollama installed on the client):

   ```
   echo "alias ollama3='OLLAMA_HOST=100.94.80.20:11434 ollama'" >> ~/.bashrc
   source ~/.bashrc
   ollama3 run qwen38-coder
   ```

### **7.4 Windows or phone clients** (not tested)

- **Windows:** install Tailscale and sign in to the same network. Use the same OpenCode config, normally at `%USERPROFILE%\.config\opencode\opencode.json`. In PowerShell:

  ```
  curl.exe http://100.94.80.20:11434/api/tags
  $env:OLLAMA_HOST="100.94.80.20:11434"; ollama run qwen38-coder
  ```

- **Phone:** install Tailscale, then use a chat app that supports Ollama, with server URL `http://100.94.80.20:11434`.

### **7.5 Measured speed** (2026-12-01, 32K context, one run each)

| | ThinkStation (local) | node3 |
|---|---|---|
| Model on GPU | 50% | 100% |
| Reading prompt | 235 tok/s | 577 tok/s |
| Writing reply | 2.4 tok/s | 18.8 tok/s |
| OpenCode file-read test | 3 min 5 s | 44 s |

### **7.6 Troubleshooting**

- **Connection refused:** check that Ollama is running on the server, and its `OLLAMA_HOST`.
- **Timeout:** check that the server is on, `tailscale status`, and the firewall.
- **Slow:** run `ollama ps` against the server. `PROCESSOR` should say `100% GPU`.
- **Model missing in OpenCode:** run `opencode models` and restart OpenCode.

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
      
