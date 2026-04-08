# Z.Y.P.H.E.R. — Advanced Tactical Assistant

> **"Zenith Electronic Personal Hybrid and Yielding Responder"**

Z.E.P.H.Y.R. is a premium, tactical AI assistant designed for high-precision execution and complex multi-step automation. Built with a modular architecture, it combines a high-performance voice pipeline with a distributed tool backend.

| Component | Function |
|-----------|-----------|
| **Tactical Server** (`uv run zephyr`) | A [FastMCP](https://github.com/jlowin/fastmcp) server providing core intelligence, web connectivity, and system automation tools over SSE. |
| **Voice Nexus** (`uv run zephyr_voice`) | A [LiveKit Agents](https://github.com/livekit/agents) pipeline providing real-time voice interaction with ultra-low latency, powered by OpenRouter and Sarvam AI. |

---

## ⚡ Operational Flow

```mermaid
graph TD
    Mic[Microphone] --> STT(Sarvam Saaras v3)
    STT --> LLM(OpenRouter Tactical Core)
    LLM <--> MCP(Zephyr MCP Server)
    MCP --> Web[Web Intelligence]
    MCP --> Sys[System Automation]
    LLM --> TTS(Sarvam Bulbul v3)
    TTS --> Speaker[Speaker / LiveKit Room]
```

The Voice Nexus communicates with the Tactical Server via SSE at `http://127.0.0.1:8000/sse`, enabling real-time tool execution and environmental control.

---

## 📂 Project Architecture

```text
zephyr-tactical-assistant/
├── server.py           # uv run zephyr       → Launches the Tactical MCP Server
├── agent_zephyr.py     # uv run zephyr_voice → Launches the Voice Nexus Agent
├── pyproject.toml      # Dependency and script management
├── .env.example        # Configuration template
│
└── zephyr/             # Core Package
    ├── config.py       # Security & Environment handling
    ├── tools/          # Tactical Tool Modules
    │   ├── web.py      # Intelligence: News, Search, Web Analysis
    │   ├── system.py   # Control: Time, System Metrics, Apps, Files
    │   └── utils.py    # Logic: Data Formatting & Processing
    ├── prompts/        # Tactical Templates (Summarization, Code Analysis)
    └── resources/      # Static & Dynamic Knowledge Assets
```

---

## 🛠 Deployment Guide

### 1. Prerequisites

- **Python ≥ 3.11**
- [**uv**](https://github.com/astral-sh/uv) — Fast Python Package Manager
- **LiveKit Cloud** Project (for voice connectivity)
- **API Keys**: OpenRouter (LLM), Sarvam AI (STT/TTS)

### 2. Initialization

```bash
# Clone the repository
git clone https://github.com/<your-username>/zephyr-advanced-assistant.git
cd zephyr-advanced-assistant

# Synchronize dependencies and prepare virtual environment
uv sync
```

### 3. Environment Configuration

```bash
# Initialize your local environment
uv run zephyr_init_env

# Edit .env and provide your deployment-specific keys
```

### 4. Direct Execution

**Terminal 1 — Tactical Server**
```bash
uv run zephyr
```

**Terminal 2 — Voice Nexus**
```bash
uv run zephyr_voice
```

Connect via the [LiveKit Agents Playground](https://agents-playground.livekit.io) to interact with Z.E.P.H.Y.R.

---

## ⚙️ Configuration Matrix

| Variable | Requirement | Description |
|----------|-------------|-------------|
| `LIVEKIT_URL` | ✅ | Your LiveKit Cloud endpoint. |
| `OPENROUTER_API_KEY` | ✅ | Primary reasoning engine access. |
| `SARVAM_API_KEY` | ✅ | Tactical STT/TTS engine access. |
| `ZEPHYR_ENABLE_PC_AUTOMATION` | ⚙️ | Enables local file and application control. |
| `ZEPHYR_ENABLE_SHELL` | ⚙️ | Enables guarded PowerShell execution. |
| `ZEPHYR_ENABLE_AUTOPILOT` | ⚙️ | Enables complex multi-step instruction sequences. |

### Tactical Automation Tools

When high-level permissions are enabled (`ZEPHYR_ENABLE_PC_AUTOMATION=1`), Zephyr gains the following capabilities:

- **System Recon**: `list_files`, `search_files`, `get_system_info`.
- **Data Acquisition**: `read_text_file`, `search_web`, `fetch_url`.
- **Operational Control**: `launch_app`, `open_url`, `run_powershell`.
- **Workflow Execution**: `run_instruction_plan` (Autopilot).

---

## 📝 License

Distributed under the MIT License.

## 📡 Automated Synchronization

For continuous deployment and local backup, Zephyr includes automated Git synchronization tools located in the `scripts/` directory. These can be run manually or registered as high-priority Windows Scheduled Tasks.
