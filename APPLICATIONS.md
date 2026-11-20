# Applications to be run on my DGX Spark

????

# Table of Contents

## VLM WebUI
## Comfy UI
## Claude Code
## Open Code
## OpenClaw
## NemoClaw

---

## VLM WebUI

I followed the NVIDIA cookbook for this browser-based app that feeds video streams from webcams into LLMs and gets text output.

### Installation and Setup

First create a Python virtual environment for this app and then install the required Python packages.

```bash
python3 -m venv vlmEnv
source ${HOME}/Code/DGX_Spark/services/VLM_WebUI/vlmEnv/bin/activate
pip install -r requirements.txt
```

##### VlmuiStart.sh

Script to start up VLM WebUI on DGX Spark. Offers a brower interface on `https://<hostname>:8090/`.

### Live VLM WebUI

This web-app allows you to connect one of the available Vision-Language/Multi-modal models in the local Ollama server (with `http://<hostname>:<portnum>/v1`) with a video stream supplied by either a webcam attached to the machine on which the browser is currently running, or to network-attached webcams (by way of an RTSP connection, e.g., with `rtsp://<user>:<passwd>@<hostname>:<portnum>/<path>`).

In addition to selecting the video source and the VLM, you can select how frequently the VLM should sample the stream by selecting the Frame Processing Interval, in number of frames.
Furthermore, there are a set of pre-defined prompts that can be selected from the Quick Presets menu, or a custom prompt can be entered in the given prompt box.
The max number of tokens to use can also be given.

The app shows a preview of the connected video stream, as well as the key resource stats of the DGX spark system -- i.e., GPU utilization, VRAM usage, CPU utilization, and system RAM use.


## Comfy UI

ComfyUI is a popular tool for generative image and animation generation. It is a graph-oriented tool (similar to blender) that allows different modules to be connected into a "workflow" (i.e., a graph of modules) that can be used to generate different types of output.

For example, ????
**TBD**

### Installation and Setup

First, clone the repo into a local directory on the DGX Spark (e.g., `git clone https://github.com/comfyanonymous/ComfyUI.git`), then create a Python virtual environment for this app, and then install the required Python packages.

```bash
python3 -m venv cuiEnv
source ${HOME}/Code/DGX_Spark/services/ComfyUI/vlmEnv/bin/activate
pip install -r ${HOME}/Code2/ComfyUI/requirements.txt
```

##### comfyUiStart.sh

Script to start up ComfyUI on the DGX Spark. Offers a brower interface on `https://<hostname>:8090/`.


## Claude Code

Two client variants are available, differing only in which backend they target:

| Variant | Script | Backend | Port |
|---------|--------|---------|------|
| Ollama | `clients/ClaudeCode/ollama/startClaudeCodeOllama.sh` | Ollama (GGUF) | 11434 |
| vLLM | `clients/ClaudeCode/vllm/startClaudeCodeVllm.sh` | vLLM (HF/FP8) | 8000 |

```bash
# vLLM-backed Claude Code (preferred — higher throughput)
./clients/ClaudeCode/vllm/startClaudeCodeVllm.sh [<workspace-dir> [<model-alias>]]
# model-alias must match VLLM_SERVED_NAME in services/DGX_Services/.env

# Ollama-backed Claude Code (for GGUF models)
./clients/ClaudeCode/ollama/startClaudeCodeOllama.sh [<workspace-dir> [<model>]]
```

* Best coding models for running locally (in order of preference)
  - qwen3-coder:30b (Ollama)
  - gpt-oss:20b (Ollama)
  - deepseek-coder-v2:latest (Ollama)


## Open Code

**TBD**


## OpenClaw

From NVIDIA's documentation: "OpenClaw is a local-first AI agent that can remember conversations, adapt to your usage, uses context from your files and apps, and can be extended with community skills."

The OpenClaw Gateway runs as a daemon and is the main server process for the agent. It manages the agents, the application state, and sessions. It does token-based authentication for the WebUI and CLI.
All clients (e.g., CLI, TUI, WebUI, mobile apps, HA-side scripts, etc.) connect to the Gateway by way of WebSockets.
It takes user inputs (e.g., chat, commands, web requests, etc.) and calls from tools (e.g., shell, HTTP, HA, etc.) and returns the agent's replies and events to the caller.

### Direct Use

????

The installer installs all dependencies for OpenClaw, including Node.js and npm.

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

This is an inherently insecure app, so they are up-front about needing to be careful with it.

* They recommend this as a baseline:
  - pairing/allowlists and mention gating
  - multi-user/shared inbox: split trust boundaries (separate gateway/credentials, ideally separate OS users/hosts)
  - Sandbox and least-privilege tools
  - Shared inboxes: isolate DM sessions (`session.dmScope: per-channel-peer`) and keep tool access minimal
  - Keep secrets out of the agent’s reachable filesystem
  - Use the strongest available model for any bot with tools or untrusted inboxes

* They also recommend running these commands regularly:
  - `openclaw security audit --deep`
  - `openclaw security audit --fix`
And read: https://docs.openclaw.ai/gateway/security

I connect it to my Ollama instance running on the DGX Spark, in local-only mode.
I skipped channels and will add channel selections later. Options that I'm interested in include: Google Chat, Signal, Telegram, and WhatsApp.
I also skipped search provider for now. I can configure it later with `openclaw configure --section web`.
I installed the missing skill dependencies that I think I'll need at first.

Skills are commonly shipped using Homebrew, so I have to install it on the DGX Spark.
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
Also have to install uv.
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Can add the optional Android app for camera/canvas features.

The Gateway Token provides shared auth for the Gateway and Control UI.
  * Token stored in: `~/.openclaw/openclaw.json` (gateway.auth.token) or OPENCLAW_GATEWAY_TOKEN.
  * view Token: `openclaw config get gateway.auth.token`
  * generate token: `openclaw doctor --generate-gateway-token`
The Web UI keeps dashboard URL tokens in memory for the current tab and strips them from the URL after load.
You can open the dashboard anytime with: `openclaw dashboard --no-open`
  * if prompted, paste the token into Control UI settings (or use the tokenized dashboard URL).

The setup script writes config info into `~/.openclaw/openclaw.json`.

Startup Optimizations suggested for low-power hosts:
```bash
export NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache
mkdir -p /var/tmp/openclaw-compile-cache
export OPENCLAW_NO_RESPAWN=1
```

Consider running OpenClaw as a service:
```bash
sudo systemctl enable --now openclaw.service
```
OpenClaw works best with a context window of 32K tokens or more.
```bash
ollama run gpt-oss:120b
/set parameter num_ctx 32768
^D
```

#### Installation and Setup

#### Configuration Files

All of the instructions and state are contained in Markdown files in `~/.openclaw/workspace/`.

The basic workspace files are:
* SOUL.md: the OpenClaw agent's identity (sets personality, tone, boundaries)
  - this is treated as part of the system prompt and is read at that start of each session
  - this shapes who the agent is and how it behaves
* BOOTSTRAP.md: First-run setup
  - run once the first time someone chats with this agent
  - this sets the user's name and persona, teaches the agent about the user
  - initializes the basic workspace files
  - used only on the first chat, subsequently the agent uses SOUL.md, USER.md, and MEMORY.md
* USER.md: stable, static, and concise information about the user (stable facts about the user)
  - this is the agent's profile of the user
  - it is loaded into the system prompt at the start of every session
  - add your base identity, context and preferences, technical environment notes, and soft ground rules, e.g.,
    * name/nickname, timezone, main uses cases (e.g., HA, Python, SDR, etc.)
    * preferred style (e.g., bullets vs. prose), concise vs. verbose, use of code examples
    * constraints on the agent (e.g, never suggest risky shell commands without confirmation)
    * typical os and HW (e.g., Ubuntu 24.04, DGX Spark), services in use (e.g., HA), tools (e.g., Docker, Python, SublimeText, etc.)
    * how you want the agent to behave (e.g., prefer step-by-step instructions, always ask before running destructive/risky commands)
* MEMORY.md: ? (facts learned over time from conversations)
  - dynamic, updates over time
* IDENTITY.md: short file loaded first in every new session
  - agent's name (e.g., ????)
  - agent's role (e.g., Home Manager, Code Sidekick, etc.)
  - vibe (e.g., witty, stoic, snarky, curious, etc.)
  - agent's signature emoji
  - avatar: point to an image in the workspace (e.g., 'avatars/agent.png') or a URL that the WebUI can load
* TOOLS.md: ?
  - 
* AGENTS.md: ? (rules, routing, and "how to behave")
  - when to speak, memory policies, safety
  - ?
* STYLE.md: controls how the agent talks and formats its replies
  - ?

#### Operation and Use Examples

* Control UI
  - Web UI: http://127.0.0.1:18789/
  - Web UI (with token): http://127.0.0.1:18789/#token=<token>
  - Gateway WS: ws://127.0.0.1:18789
  - Docs: https://docs.openclaw.ai/web/control-ui
* Start TUI to "Hatch your bot"
  - defining action that personalizes the agent
  - 

* Selected CLI Commands
  - Docs: https://docs.openclaw.ai/cli
  - `openclaw --version`
  - `openclaw status`
  - `openclaw logs`
  - `openclaw doctor`: ?
  - `openclaw update`: ?
  - `openclaw security audit --deep`: ?
  - `openclaw ?`: ?
  - Examples:
    * `openclaw models --help`: show detailed help for the models command
    * `openclaw channels login --verbose`: link personal WhatsApp Web and show QR + connection logs
    * `openclaw message send --target +15555550123 --message "Hi" --json`: send via your web session and print JSON result
    * `openclaw gateway --port 18789`: run the WebSocket Gateway locally
    * `openclaw --dev gateway`: run a dev Gateway (isolated state/config) on ws://127.0.0.1:19001
    * `openclaw gateway --force`: kill anything bound to the default gateway port, then start it
    * `openclaw gateway ...`: gateway control via WebSocket
    * `openclaw agent --to +15555550123 --message "Run summary" --deliver`: talk directly to the agent using the Gateway (optionally send the WhatsApp reply)
    * `openclaw message send --channel telegram --target @mychat --message "Hi"`: send via your Telegram bot
    * `openclaw doctor --generate-gateway-token --force`: regenerate gateway token (invalidate previous one)

#### Uninstall

* Remove OpenClaw installed via one-liner above
  - `openclaw uninstall --all --yes --non-interactive`
  - removes gateway and services and local data and config information
* Remove the CLI via npm, also removes the global package
  - `npm rm -g openclaw`
* Clean up remaining files
  - `rm -rf ~/.openclaw ~/.openclaw/workspace`
  - `rm -rf ~/.clawdbot ~/.moltbot ~/.molthub`
* If run as a service, disable and remove it
  - ```bash
systemctl --user disable --now openclaw-gateway.service
rm -f ~/.config/systemd/user/openclaw-gateway.service
systemctl --user daemon-reload
    ```
* Verify that it has been removed
  - ```bash
which openclaw
openclaw --version
    ```

### Containerized Use

????


## NemoClaw

A wrapper for OpenClaw that provides improved security.

**TBD**

