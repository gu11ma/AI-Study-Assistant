# 🏗 AI Study Assistant - Architecture

## 📌 Overview

The AI Study Assistant is an automated document processing system that combines workflow orchestration, artificial intelligence, cloud storage, and messaging services to generate personalized study summaries.

The system allows users to request a study summary through Telegram. The workflow automatically processes the request, retrieves relevant documents from Google Drive, extracts information from PDFs, generates a summary using OpenAI, converts the result into a PDF document, and delivers the final file back to the user.

---

# 🧩 System Architecture

The system is composed of the following main components:

## 👤 User Interface Layer

### Telegram Bot

Responsible for the interaction between the user and the system.

Responsibilities:

- Receive user requests.
- Send generated summaries.
- Provide the final communication channel.

---

## ⚙️ Orchestration Layer

### n8n Workflow

The central component responsible for coordinating all processes.

Responsibilities:

- Receive events from Telegram.
- Control the execution flow.
- Connect external services.
- Manage data transformation between steps.

---

## 🧠 Artificial Intelligence Layer

### OpenAI

Used for natural language processing and content generation.

Responsibilities:

- Understand user requests.
- Extract relevant information from messages.
- Generate structured study summaries.

---

## ☁️ Data Storage Layer

### Google Drive API

Responsible for storing and retrieving study materials.

Responsibilities:

- Search documents.
- Locate relevant PDFs.
- Provide source materials for processing.

---

## 📄 Document Processing Layer

Responsible for transforming raw documents into usable information.

Responsibilities:

- Download PDF files.
- Extract text content.
- Consolidate information from multiple documents.

---

## 📝 Document Generation Layer

Responsible for creating the final study material.

Responsibilities:

- Format generated content.
- Convert HTML content into PDF.
- Prepare the final document.

---

# 🔄 Data Flow

The system follows this process:

1. User sends a request through Telegram.
2. n8n receives and processes the message.
3. OpenAI interprets the user's intention.
4. Google Drive is searched for relevant materials.
5. PDF documents are downloaded and processed.
6. Extracted content is sent to OpenAI.
7. A structured summary is generated.
8. The summary is converted into PDF format.
9. The final document is sent back through Telegram.

---

# 🎯 Design Decisions

## Why n8n?

n8n was chosen as the workflow orchestration platform because it allows visual automation, easy API integration, and rapid development of AI-powered workflows.

## Why Telegram?

Telegram provides a simple interface for users and offers an accessible Bot API for automated interactions.

## Why OpenAI?

Large Language Models were used because they are capable of understanding natural language requests and generating structured educational content.

## Why Google Drive?

Google Drive provides a practical cloud storage solution for managing study materials.

---

# 🚀 Future Improvements

Possible architecture improvements:

- Add a database for user history.
- Implement authentication.
- Add vector database search (RAG).
- Create multi-agent workflows.
- Add monitoring and logging.