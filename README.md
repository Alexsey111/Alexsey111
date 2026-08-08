# 👋 Hi, I'm Alexsey

### AI Developer · Prompt Engineer · AI Automation · Vibe Coder

Создаю AI-приложения, интеллектуальных ботов и автоматизации
с использованием LLM, Prompt Engineering и AI-assisted development.

Мой подход — не просто использовать готовую LLM, а строить вокруг неё
работающие системы: поиск и обработка данных, RAG, AI-агенты,
автоматизация бизнес-процессов, API-интеграции и пользовательские интерфейсы.

---

## 🚀 What I Do

- 🤖 AI Application Development
- 🧠 Prompt Engineering
- ⚡ Vibe Coding / AI-assisted Development
- 🔄 AI Automation
- 🧩 LLM Applications
- 📚 RAG & Vector Search
- 🤝 AI Agents & Orchestration
- 🔗 API & LLM Integrations
- 💬 Telegram AI Bots
- 🐍 Python Backend Development

---

## 🛠️ Tech Stack

### AI / LLM

`OpenAI API` `DeepSeek API` `GigaChat`
`Prompt Engineering` `RAG`
`Embeddings` `Vector Search`

### AI Systems

`AI Agents` `MCP` `LLM Orchestration`
`BM25` `ChromaDB` `pgvector`

### Development

`Python` `FastAPI` `SQLAlchemy`
`PostgreSQL` `Redis` `Docker` `Git`

### Bots & Integrations

`aiogram` `REST API` `Webhooks`

### AI-assisted Development

`Claude Code` `Codex` `Cursor`
`Vibe Coding`

---

# ⭐ Selected Projects

## 🧑‍💼 Career Copilot

**AI Career Assistant for Job Search**

AI-копилот для соискателя, который автоматизирует подготовку
к отклику на вакансию.

### What it does

- 📄 импорт и анализ резюме;
- 👤 формирование профиля кандидата и банка достижений;
- 🔍 анализ вакансий;
- 🎯 сопоставление требований вакансии с опытом кандидата;
- 📝 создание адаптированного ATS-совместимого резюме;
- ✉️ генерация сопроводительных писем;
- 📊 проверка документов;
- 🎤 подготовка к собеседованию;
- 📋 отслеживание откликов.

Проект использует сочетание детерминированной логики и LLM:
структурированный анализ выполняется алгоритмами, а LLM используется
там, где требуется генерация и улучшение естественного языка.

**Stack:** Python · FastAPI · PostgreSQL · Redis · SQLAlchemy · Docker · LLM

👉 [View project](https://github.com/Alexsey111/career-copilot)

---

## ⚖️ Legal Consultation Bot

**RAG-powered Telegram Bot**

Telegram-бот для юридических консультаций по Гражданскому кодексу РФ.

Система не полагается только на знания LLM:
перед генерацией ответа выполняется поиск релевантных статей
в базе знаний.

### Key features

- 📚 база знаний на основе ГК РФ;
- 🔎 гибридный поиск;
- 🔢 прямой поиск по номеру статьи;
- 🔍 BM25 full-text search;
- 🧠 Vector Search;
- 🗄️ ChromaDB;
- 🤖 генерация ответа через OpenAI API;
- 💬 Telegram interface.

Гибридный поиск объединяет точный поиск по статьям, BM25
и семантический поиск по embeddings.

**Stack:** Python · aiogram · OpenAI API · ChromaDB · BM25 · Embeddings

👉 [View project](https://github.com/Alexsey111/bot_for_legal_consultations)

---

## 🎙️ Transcription Service

**Agentic System for Audio & Video Processing**

Агентная система для транскрибации и структурирования
разнородного аудио/видео контента в готовый к редактуре текст.

Архитектура построена вокруг LLM-оркестратора и MCP
и состоит из набора специализированных сервисов.

### Key features

- 🎧 обработка аудио и видео;
- 📝 транскрибация;
- 👥 диаризация;
- 🧠 LLM post-processing;
- 🤖 LLM orchestration;
- 🔌 MCP integration;
- 🧩 микросервисный pipeline;
- 💬 Telegram frontend;
- 🌐 Web frontend;
- 🧪 E2E и contract tests.

Проект также содержит AI-assisted development infrastructure:

- `.claude/skills/`;
- `.claude/agents/`;
- `CLAUDE.md`;
- специализированные субагенты;
- архитектурную документацию.

**Stack:** Python · FastAPI · Redis Streams · MCP · LLM · Docker · Telegram

👉 [View project](https://github.com/Alexsey111/transcription_service)

---

## 👁️ FaceID Core

**AI Face Recognition & Liveness Service**

Backend-сервис распознавания лиц для систем контроля физического доступа.

Сервис выполняет полный pipeline биометрической проверки:

`Face Detection → Quality Check → Liveness → Embedding → Vector Search → Decision`

### Key features

- 👤 face detection;
- 🔎 face recognition;
- 🧠 face embeddings;
- 🛡️ liveness detection;
- 🎯 quality gate;
- 🔐 encrypted biometric embeddings;
- 🔍 vector similarity search;
- ⚡ asynchronous processing;
- 📡 HTTP API;
- 🐳 Docker deployment;
- 📊 monitoring and evaluation.

Сервис возвращает структурированный результат:

`match` · `no_match` · `low_confidence` · `spoof_detected` · `quality_reject`

**Stack:** Python · FastAPI · InsightFace · ONNX · PostgreSQL · pgvector · Redis · MinIO · Docker

👉 [View project](https://github.com/Alexsey111/faceid-core)

---

## 🔄 AI Triage Service

**LLM-powered Business Process Automation**

MVP-сервис первичной обработки обращений.

LLM автоматически определяет категорию обращения,
создаёт черновик ответа и передаёт сомнительные случаи оператору.

### Workflow

`Incoming Request`
→ `Classification`
→ `Confidence Check`
→ `Draft Reply`
→ `Human Escalation`

### Key features

- 🏷️ классификация обращений;
- ✍️ генерация черновика ответа;
- 📊 confidence scoring;
- 👨‍💼 human escalation;
- 💾 история обращений;
- 🛡️ rate limiting;
- 🔁 LLM fallback;
- 🌐 REST API;
- 🐳 Docker deployment.

**Stack:** Python · FastAPI · DeepSeek API · SQLite · Docker

👉 [View project](https://github.com/Alexsey111/AI-service-for-processing-requests)

---

# 🧠 My Approach

Я рассматриваю LLM как часть системы, а не как замену всей
бизнес-логике.

Мой рабочий подход:

**1. Problem Analysis**

Определение задачи, ограничений и ожидаемого результата.

↓

**2. AI Workflow**

Определение, где действительно нужен LLM,
а где надёжнее использовать обычную программную логику.

↓

**3. Prompt Engineering**

Проектирование промптов, контекста и формата результата.

↓

**4. Vibe Coding**

Использование AI-инструментов для ускорения разработки,
рефакторинга, тестирования и документирования.

↓

**5. Automation**

Превращение отдельных операций в воспроизводимый workflow.

↓

**6. Testing & Validation**

Проверка поведения системы, обработка ошибок и edge cases.

↓

**7. Documentation**

Документирование архитектуры, запуска и принципов работы.

---

# 🎯 Current Focus

Сейчас развиваюсь в направлениях:

- AI Development
- Prompt Engineering
- AI Automation
- Vibe Coding
- LLM Applications
- AI Agents
- RAG Systems
- MCP
- AI-powered Productivity Tools

---

# 📌 Philosophy

> **AI should solve a problem, not just generate text.**

Создаю решения, в которых LLM является частью полноценного
workflow: от получения входных данных до проверенного результата.

---

# 📫 Contact

**GitHub:** [Alexsey111](https://github.com/Alexsey111)

**Telegram:** [@AlexPerm72](https://t.me/AlexPerm72)


