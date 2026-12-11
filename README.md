# DGX_Spark

Code and documents for tools and services that run on the NVIDIA DGX Spark.

As a matter of policy, I don't intend to run models directly on the DGX Spark.
I will run pretty much everything in containers and keep the base system as
stock as possible.

I have several long-running services on my DGX Spark, including:
* STT and TTS for Home Assistant Voice Assistants *(services/HAVA)*
  - this is what is used by HA and its voice satellites
* DGX Services *(services/DGX_Services)*
  - vLLM: high-performance LLM server for HuggingFace models (with OpenAI-compatible API)
  - Ollama: secondary LLM server for GGUF-format models not supported by vLLM
  - OpenWebUI: ????

Currently, the best models for DGX Spark inference execution (for given use cases) are:
* general chat, reasoning, technical questions, and occasional coding
  - `gpt-oss-120b`
* image understanding as well as text
  - `Nemotron 3.5 Super Vl` (nemotron-3-super)
* coding
  - `Qwen4-35B-A3B`
  - `qwen3-coder-next:q4_K_M`
* for dedicated coding box
  - `Qwen3-Coder-Next-FP8` with Spark-tuned vLLM container
* for VS Code: use `Continue` or `Cline` against an Open-AI-compatible local endpoint
  - `Coder-Next-FP8`: for chat, edits, and agent work
  - `Qwen2.5-Coder-3B`: separate model for autocomplete (lower latency)

In addition to the services provided here, the NVIDIA Sync launcher runs on my server and desktop machines.

My NVIDIA Sync launcher currently has:
* apps
  - Cursor
  - VSCode
* custom
  - Open WebUI
  - comfyui
  - OpenClaw

**TBD**
* add a speech/image/video generative model
* get Claude Code running on my backend -- choose best coding model to use
* Explore adding Hermes
* see what else it makes sense to add to NVIDIA Sync launcher


## Home Assistant Interactions

My Home Assistant Server uses the DGX Spark to run STT and TTS models, as well
Ollama-based multi-modal and text-only conversation agents.

I'm also running a Portainer agent on the DGX Spark for monitoring/updating
the local containers from my HA Desktop GUI.

Scripts for managing the local portainer agent are in '~/Code/linuxTools/scripts/'.

### Home Assistant Voice Assistant STT and TTS Services *(services/HAVA/)*

I'm running the Piper and Whisper containers on my DGX Spark to provide STT and TTS services to my Home Assistant's Voice Assistant feature.

The default Whisper model is `large-v3-turbo`, which has significantly higher accuracy than the previous (`medium-int8`) default while still being fast on a GPU.

#### Home Assistant Configuration

The STT/TTS services use the Wyoming protocol and are configured in HA as Wyoming integrations on ports 10300 (Whisper) and 10200 (Piper).

For the **conversation agent** (LLM), HA must use the **OpenAI Conversation** integration
pointing at vLLM rather than the Ollama integration:
- Endpoint: `http://spark-8d0d.lan:8000/v1`
- API key: `vllm` (any value works)
- Model: the `VLLM_SERVED_NAME` alias set in `services/DGX_Services/.env`

#### HA STT/TTS Service Tools

* Startup Both Services

```bash
# Use default values (large-v3-turbo + en_US-lessac-medium)
docker compose up -d

# Or override on the command line:
STT_MODEL_NAME=large-v3 \
VOICE_NAME=de_DE-jonas \
docker compose up -d
```

* Stop Both Services

```bash
docker compose down
```

* Update Both Containers

```bash
docker compose down
docker pull rhasspy/wyoming-piper:latest
docker pull rhasspy/wyoming-whisper:latest
docker compose up -d
```


## DGX Services *(services/DGX_Services)*

My DGX Spark system runs a set of services that can be relied upon to be always running.
The DGX Services consist of the following container-based services:
  - **vLLM**: primary high-performance LLM server for HuggingFace/FP8 models (port 8000, OpenAI-compatible API)
  - **Ollama**: secondary LLM server for GGUF-format models not supported by vLLM (port 11434)
  - **OpenWebUI**: web-browser-accessible GUI front-end showing models from both vLLM and Ollama (port 12000)

vLLM uses NVIDIA's optimized container (`nvcr.io/nvidia/vllm`) and delivers significantly
higher throughput than Ollama via PagedAttention and continuous batching. The active model
and configuration are set in `services/DGX_Services/.env`; edit this file and restart the
vllm container to swap models.

All of the containers that comprise the DGX Services are started and stopped by using the 'docker-compose.yml' file.
You start all the services with `docker compose up -d` and stop them all with `docker compose down`.
You can monitor the logs of all of the services with `docker compose logs`.
The individual containers can still be managed with standard docker commands, but it is preferred to use docker compose commands. For example, to start only vLLM: `docker compose up -d vllm`.

Currently, the STT/TTS containers are run by a separate service, called HAVA. I am considering moving these services under the DGX Services umbrella.

### vLLM Service

vLLM is the primary LLM server, serving HuggingFace (and FP8-quantized) models with
an OpenAI-compatible API on port 8000. Model configuration lives in `services/DGX_Services/.env`:

```bash
# To swap models:
# 1. Edit VLLM_MODEL and VLLM_SERVED_NAME in services/DGX_Services/.env
# 2. docker compose restart vllm
# 3. Verify: curl http://spark-8d0d.lan:8000/v1/models
```

HuggingFace model weights are cached in `/home/jdn/Data/vLLMModels/`.

#### vLLM Recipes for Models of In DGX Spark

Goto https://recipes.vllm.ai/browse?panel=open&hw=dgx_spark_gb10 to find all of the
vLLM Recipes that have been verified to run on the DGX Spark.

* Qwen4-35B-A3B
  - Qwen4 multimodal MoE (35B with 3B active, plus 20B N-gram embeddings and 2B MTP) with a native NVFP4 KV cache, built-in MTP and a 1M-token context window
  - https://huggingface.co/Qwen/Qwen4-35B-A3B
  - 
* NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16
  - NVIDIA Nemotron 3.5 Lightning hybrid Mamba-MoE (30B total / 3B active) with NVFP4 and BF16 checkpoints, 1M context, and MTP / DSpark / DFlash speculative decoding
  - https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4
  - 
* MiniMax-H3
  - Open-weight general-purpose multimodal generation model — jointly generates 24 FPS video with native stereo audio from text, image, video, and audio references, served via vLLM-Omni
  - https://huggingface.co/MiniMaxAI/MiniMax-H3
  -  
* diffusiongemma-26B-A4B-it
  - Google's DiffusionGemma — a block-diffusion language model built on Gemma 4's MoE backbone (26B total / 4B active). Generates tokens via iterative denoising over a fixed-length canvas rather than left-to-right autoregressive decoding, enabling ...
  - https://huggingface.co/google/diffusiongemma-26B-A4B-it
  - 
* gemma-4-26B-A4B-it
  - Google's Gemma 4 MoE multimodal model (26B total / 4B active) with 128 fine-grained experts, top-8 routing, thinking mode, and tool-use protocol.
  - https://huggingface.co/Google/gemma-4-26B-A4B-it
  - 

**FIXME** Change the old version that uses .env in DGX_Services once I figure out what will run persistently

**vLLM (HuggingFace/FP8 — port 8000):** Set `VLLM_MODEL` in `services/DGX_Services/.env`.

|  Model (HF ID)  |  Source  |  Features  |  My Use Cases  |
|-----------------|----------|------------|----------------|
| nvidia/Llama-3.1-8B-Instruct-FP8 | NVIDIA | FP8-quantized, fast | default vLLM model |

### Ollama Service

Ollama is retained as a secondary server for GGUF-format models that vLLM does not support.
All new models should prefer HuggingFace format and be served through vLLM.

The Ollama container stores its data (including downloaded models) in the volume 'ollama', and the Open-WebUI container stores its persistant data in the 'open-webui' volume.

**Ollama (GGUF — port 11434):** Use `ollama pull <name>` as before.

#### Ollama Scripts

* ${HOME}/bin/
  - ollamaList.sh: list models available for download from the Ollama website
    * --> TODO move these to DGX_Spark
  - ollamaModels.sh: list the models currently loaded in the local Ollama container
  - ollamaPull.sh: pull a model from the Ollama website into the local Ollama container
* ${HOME}/Code/DGX_Spark/services/Ollama/
  - ollamaModels.sh: list the models currently loaded in the Ollama container on the DGX Spark
  - ollamaPrompt.sh: issues a prompt to the desired LLM model running on the DGX Spark
  - ollamaUpdate.sh: update the Ollama container on the DGX Spark
  - ollamaVersion.sh: print the version of the current Ollama instance running on the DGX Spark

#### Ollama Models of Interest

|  Model Name:Size  |  Source  |  Features  |  My Use Cases  |
|-------------------|----------|------------|----------------|
| codellama:70b | Meta | generating and discussing code, built on Llama2 | coding assistant |
| deepseek-coder-v2:latest | Deepseek | MoE, code LLM, comparable to GPT4-Turbo | coding assistant |
| glm-4.7-flash:latest | ? | 30b-A3B MoE | OpenClaw default model |
| gpt-oss:20b | OpenAI | reasoning, agentic, developer | Home Assistant Voice Assistant |
| gpt-oss:120b | OpenAI | reasoning, agentic, developer | Home Assistant Voice Assistant, HA Chat |
| llama3.1:70b | Meta | large context | Home Assistant Voice Assistant, HA Chat |
| llama4:16x17b | Meta | multi-modal | coding assistant |
| nemotron-cascade-2:30b | NVIDIA | MoE, 3B activated, reasoning/agentic | undetermined |
| nemotron-3-nano:30b | NVIDIA | efficient, agentic | undetermined |
| nemotron-3-super:120b | NVIDIA | MoE, 12B activated | undetermined |
| qwen3:4b | Qwen | MoE | Home Assistant Voice Assistant |
| qwen3.5:35b | Qwen | multi-modal | undetermined |
| qwen3-vl:32b | Qwen | vision-language | streaming VLM |
| starcoder2:15b | BigCode | coding | coding assistant |

### Open WebUI Service

????

From the Open-WebUI browser page, you can select models to download from the Ollama website.
I'm currently experimenting with various models. Below are the models I currently have loaded and their features and my use cases for them.

I set 'WEBUI_AUTH = "false"' because my system is not shared.
I am running Open-WebUI without any auth because it's on my private network, and I run it on port 12000 so that it can be run via the NVIDIA Sync app. Ollama listens on port 11434 so that both Open-WebUI and Home Assistant can access it.

#### Open-WebUI Scripts

* ${HOME}/Code/DGX_Spark/services/Open-WebUI/
  - openWebUiUpdate.sh: update the Open-WebUI container on the DGX Spark
