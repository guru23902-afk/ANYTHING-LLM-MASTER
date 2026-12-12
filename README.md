# 🤖 AnythingLLM

> A full-stack, self-hostable AI document assistant and agent platform built by [Mintplex Labs](https://mintplexlabs.com).  
> Chat with your documents using any LLM and vector database, run powerful AI agents, and embed a chat widget into any website.

![Version](https://img.shields.io/badge/version-1.21.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Node](https://img.shields.io/badge/node-%3E%3D22.12.0-brightgreen)

---

## 📋 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Quick Start (Docker)](#-quick-start-docker)
- [Manual Setup](#-manual-setup)
- [Configuration](#-configuration)
- [LLM Providers](#-supported-llm-providers)
- [Vector Databases](#-supported-vector-databases)
- [Embedding Engines](#-supported-embedding-engines)
- [AI Agent Skills](#-ai-agent-skills)
- [Audio Support](#-audio-support)
- [Cloud Deployment](#-cloud-deployment)
- [License](#-license)

---

## ✨ Features

- 📄 **Chat with Documents** — Upload PDFs, DOCX, XLSX, EPUB, HTML, audio files, and more
- 🤖 **AI Agents** — Web browsing, web scraping, file creation, SQL queries, Gmail, Google Calendar, Outlook, image generation, memory, and more
- 🔌 **40+ LLM Providers** — OpenAI, Anthropic, Gemini, Ollama, Groq, Mistral, DeepSeek, Bedrock, and many more
- 🗄️ **9 Vector Databases** — LanceDB (default, local), Pinecone, Chroma, Qdrant, Weaviate, Milvus, pgvector, Zilliz, Astra DB
- 👥 **Multi-user Mode** — Custom roles, invites, and workspace-level permissions
- 🌐 **Embeddable Widget** — Drop a chat widget into any website with per-domain allowlisting
- 🧩 **MCP Support** — Connect Model Context Protocol servers to extend agent tools
- 🧠 **Agent Memory** — Persistent memory extraction across conversations
- 📅 **Scheduled Jobs** — Run automated LLM tasks on a cron schedule
- 🔒 **Self-hosted** — Your data stays on your machine
- 🌍 **i18n Ready** — Multi-language support via i18next
- 📱 **Mobile Support** — Mobile device API endpoints included
- 🔔 **Web Push Notifications** — Push alerts for agent and job completions
- 💬 **Telegram Integration** — Connect workspaces to Telegram bots

---

## 🏗️ Architecture

This is a monorepo with five independent packages:

| Package | Stack | Description |
|---|---|---|
| `server/` | Node.js + Express | REST & WebSocket API, all business logic |
| `frontend/` | React 18 + Vite | Main web UI |
| `collector/` | Node.js + Express | Document ingestion microservice |
| `embed/` | JS Widget | Embeddable chat widget for third-party sites |
| `browser-extension/` | Browser Extension | Web content clipper |

**Data layer:** SQLite via Prisma (default). Supports 35+ database models covering workspaces, users, documents, chats, agents, memory, scheduled jobs, and more.

---

## 🚀 Quick Start (Docker)

```bash
# Clone the repo
git clone https://github.com/guru23902-afk/ANYTHING-LLM-MASTER.git
cd ANYTHING-LLM-MASTER

# Copy and configure environment
cp docker/.env.example docker/.env
# Edit docker/.env with your LLM API keys and settings

# Build and run
docker compose -f docker/docker-compose.yml up -d
```

Then open **http://localhost:3001** in your browser.

---

## ⚙️ Manual Setup

Requires **Node.js >= 22.12.0** and **Yarn**

### 1. Server
```bash
cd server
cp .env.example .env
# Edit .env with your LLM provider, vector DB, and other settings
yarn install
yarn dev
```

### 2. Collector (separate terminal)
```bash
cd collector
yarn install
yarn dev
```

### 3. Frontend (separate terminal)
```bash
cd frontend
yarn install
yarn dev
```

The frontend runs on **http://localhost:5173** and the server on **http://localhost:3001**.

---

## 🔧 Configuration

All configuration is done via environment variables in `server/.env`. Copy `server/.env.example` to get started.

| Variable | Default | Description |
|---|---|---|
| `LLM_PROVIDER` | — | LLM provider (`openai`, `ollama`, `anthropic`, etc.) |
| `VECTOR_DB` | `lancedb` | Vector database to use |
| `EMBEDDING_ENGINE` | `native` | Embedding provider |
| `WHISPER_PROVIDER` | `local` | Speech-to-text provider |
| `TTS_PROVIDER` | `native` | Text-to-speech provider |
| `JWT_SECRET` | — | Random string for auth tokens (min 12 chars) |
| `SIG_KEY` | — | Signature key (min 32 chars) |
| `SERVER_PORT` | `3001` | Port the server listens on |
| `COLLECTOR_PORT` | `8888` | Port the collector listens on |

See [`server/.env.example`](server/.env.example) for the full list including all provider-specific keys.

---

## 🤖 Supported LLM Providers

| Provider | Type |
|---|---|
| OpenAI | Cloud |
| Anthropic (Claude) | Cloud |
| Azure OpenAI | Cloud |
| Google Gemini | Cloud |
| Google Vertex AI | Cloud |
| AWS Bedrock | Cloud |
| xAI (Grok) | Cloud |
| Groq | Cloud |
| Mistral AI | Cloud |
| Cohere | Cloud |
| DeepSeek | Cloud |
| Perplexity | Cloud |
| Together AI | Cloud |
| Fireworks AI | Cloud |
| OpenRouter | Cloud |
| Novita AI | Cloud |
| Cerebras | Cloud |
| SambaNova | Cloud |
| MoonShot AI | Cloud |
| MiniMax | Cloud |
| PPIO | Cloud |
| ZAI | Cloud |
| GiteeAI | Cloud |
| APIPie | Cloud |
| CometAPI | Cloud |
| Ollama | Local |
| LM Studio | Local |
| LocalAI | Local |
| KoboldCPP | Local |
| TextGen WebUI | Local |
| NVIDIA NIM | Local |
| Lemonade | Local |
| Foundry | Local |
| LLMMan | Local |
| PrivateMode | Local |
| omlx | Local |
| LiteLLM | Proxy |
| Generic OpenAI-compatible | Proxy |
| AnythingLLM Router | Built-in |

---

## 🗄️ Supported Vector Databases

| Database | Type |
|---|---|
| LanceDB | Local (default) |
| Chroma | Self-hosted / Cloud |
| Pinecone | Cloud |
| Qdrant | Self-hosted / Cloud |
| Weaviate | Self-hosted / Cloud |
| Milvus | Self-hosted |
| Zilliz Cloud | Cloud |
| Astra DB | Cloud |
| pgvector (PostgreSQL) | Self-hosted |

---

## 🔡 Supported Embedding Engines

Native (Xenova/Transformers.js) · OpenAI · Azure OpenAI · Ollama · LM Studio · Cohere · VoyageAI · Google Gemini · OpenRouter · LiteLLM · Lemonade · Generic OpenAI-compatible

---

## 🛠️ AI Agent Skills

Built-in agent plugins available out of the box:

| Skill | Description |
|---|---|
| Web Browsing | Search the web using 15+ search engines |
| Web Scraping | Scrape and read web pages |
| SQL Agent | Query databases via natural language |
| File System | Read and write files |
| CLI | Run shell commands |
| Generate Image | Create images via OpenAI, Ollama, Gemini, etc. |
| Create Files | Generate PDF, DOCX, Excel, CSV, presentations |
| Gmail | Read and send emails |
| Google Calendar | Manage calendar events |
| Outlook | Read and send Outlook emails |
| Memory | Persistent cross-session agent memory |
| Chat History | Access previous conversation history |
| Scheduled Jobs | Create automated recurring tasks |
| MCP Tools | Any tools from connected MCP servers |

---

## 🎙️ Audio Support

**Speech-to-Text (STT):** Local Whisper · OpenAI Whisper · Deepgram · Groq · Generic OpenAI-compatible · Lemonade

**Text-to-Speech (TTS):** Native browser · OpenAI · ElevenLabs · Kokoro · Generic OpenAI-compatible

---

## ☁️ Cloud Deployment

Ready-to-use deployment configs in `cloud-deployments/`:

| Platform | Type |
|---|---|
| AWS | CloudFormation template |
| GCP | Deployment config |
| DigitalOcean | App spec |
| Kubernetes | Helm chart + raw YAML |
| OpenShift | OpenShift manifest |
| Hugging Face Spaces | Space config |

---

## 📄 License

MIT — © [Mintplex Labs](https://mintplexlabs.com)
