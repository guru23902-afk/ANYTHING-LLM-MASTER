# 🤖 AnythingLLM

A full-stack, self-hostable AI document assistant and agent platform. Chat with your documents using any LLM and vector database, run AI agents with tool access, and embed a chat widget into any website.

---

## ✨ Features

- 📄 **Chat with Documents** — Upload PDFs, DOCX, XLSX, EPUB, audio, and more
- 🤖 **AI Agents** — Web browsing, file creation, SQL queries, Gmail, Google Calendar, Outlook, image generation, and more
- 🔌 **40+ LLM Providers** — OpenAI, Anthropic, Gemini, Ollama, Groq, Mistral, DeepSeek, Bedrock, and many more
- 🗄️ **9 Vector Databases** — LanceDB (default), Pinecone, Chroma, Qdrant, Weaviate, Milvus, pgvector, Zilliz, Astra DB
- 👥 **Multi-user Mode** — Roles, invites, and workspace-level permissions
- 🌐 **Embeddable Widget** — Drop a chat widget into any website
- 🧩 **MCP Support** — Connect Model Context Protocol servers to extend agent tools
- 🔒 **Self-hosted** — Your data stays on your machine

---

## 🏗️ Architecture

| Package | Description |
|---|---|
| `server/` | Node.js + Express REST & WebSocket API |
| `frontend/` | React 18 + Vite SPA |
| `collector/` | Document ingestion microservice |
| `embed/` | Embeddable chat widget |
| `browser-extension/` | Browser extension for web clipping |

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

Requires **Node.js >= 22.12.0**

```bash
# 1. Server
cd server
cp .env.example .env
# Edit .env with your settings
yarn install
yarn dev

# 2. Collector (separate terminal)
cd collector
yarn install
yarn dev

# 3. Frontend (separate terminal)
cd frontend
yarn install
yarn dev
```

---

## 🔧 Configuration

All configuration is done via environment variables in `server/.env`.

| Variable | Description |
|---|---|
| `LLM_PROVIDER` | Your LLM provider (e.g. `openai`, `ollama`, `anthropic`) |
| `VECTOR_DB` | Vector database to use (default: `lancedb`) |
| `EMBEDDING_ENGINE` | Embedding provider (default: `native`) |
| `JWT_SECRET` | Random string for auth tokens (min 12 chars) |

See `server/.env.example` for the full list of options.

---

## 🤖 Supported LLM Providers

OpenAI · Anthropic · Azure OpenAI · Google Gemini · Vertex AI · AWS Bedrock · Ollama · LM Studio · Groq · Mistral · Cohere · DeepSeek · Perplexity · Together AI · Fireworks AI · OpenRouter · LiteLLM · xAI (Grok) · NVIDIA NIM · Cerebras · SambaNova · and more

## 🗄️ Supported Vector Databases

LanceDB · Chroma · Pinecone · Qdrant · Weaviate · Milvus · Zilliz Cloud · Astra DB · pgvector

---

## ☁️ Cloud Deployment

Deployment configs available for:
- **AWS** (CloudFormation)
- **GCP**
- **DigitalOcean**
- **Kubernetes** (Helm chart)
- **OpenShift**
- **Hugging Face Spaces**

---

## 📄 License

MIT — © Mintplex Labs
