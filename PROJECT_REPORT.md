# LetsStudyAI — AI-Powered Study Assistant

**Course:** CSCI 4083
**Institution:** University of Louisiana at Monroe
**Team Members:** Diwakar Mahato Sudi, Pankaj Bhatta, Ranjan Lamichhane, Aadarsh Aaryal

---

## 1. Abstract

LetsStudyAI is a multi-agent AI study assistant designed to transform static study materials into an interactive learning experience. The platform utilizes a "divide and conquer" approach by splitting the AI's responsibilities into three specialized agents that share a common document context but operate independently. Built with a modern technology stack featuring a React 19 frontend and a Node.js/Express backend, the system integrates Meta's Llama 3 language models via the Groq API. To ensure high factual accuracy, the platform utilizes a custom in-memory Term Frequency-Inverse Document Frequency (TF-IDF) implementation for Retrieval-Augmented Generation (RAG), restricting the AI to user-uploaded document contexts. This report details the system architecture, multi-agent design, implementation choices, and technical trade-offs of the LetsStudyAI platform.

## 2. Introduction

### Problem Statement

The modern student faces several critical challenges in academic environments. First, students experience information overload, struggling to organize massive PDF and text documents into actionable study plans. Second, traditional study methods often rely on passive learning; simply reading notes leads to poor retention compared to active testing. Finally, standard Large Language Models (LLMs) lack context for specific classroom materials and often hallucinate information, making them unreliable for strict academic review.

### Motivation

LetsStudyAI solves these challenges with a specialized, document-aware assistant built around three independent agents: Planner, Tutor, and Evaluator. The motivation is to provide a zero-cost, high-speed, and contextually accurate learning environment tailored to a student's exact coursework, ensuring that study time is optimized and actively engaging.

### Objectives

- Develop a secure, stateful web application that manages user sessions and document uploads.
- Implement a multi-agent AI architecture that separates planning, tutoring, and evaluation.
- Construct a custom RAG pipeline to ground AI responses entirely in user-provided materials without relying on expensive external vector databases.
- Provide a highly responsive user interface with real-time feedback and progress tracking.

## 3. System Overview

### High-Level Architecture

The application utilizes a decoupled client-server architecture. The backend serves as a RESTful API interfacing with a PostgreSQL database and external AI providers.

```mermaid
graph TD
    subgraph Frontend Client
        UI[React 19 + Vite] --> Anim[Framer Motion UI/UX]
    end

    subgraph Backend Server
        API[Node.js + Express API]
        Auth[JWT + bcrypt Auth]
        API --> Auth
    end

    subgraph Data Layer
        DB[(PostgreSQL)]
        U[users Table]
        S[user_app_state JSONB]
        D[user_documents Table]
        DB --- U
        DB --- S
        DB --- D
    end

    subgraph AI Engine
        RAG[Custom TF-IDF Vector Store]
        Groq[Groq API]
        Llama[Meta Llama 3 8B/70B]
        Groq --- Llama
    end

    UI <-->|HTTP/REST JSON| API
    API <-->|SQL Queries| DB
    API <-->|Document Parsing/Chunking| RAG
    API <-->|Chat Completions| Groq
```

### Component Responsibilities

- **Frontend:** Built with React 19 and Vite for next-generation rendering speed. It manages client-side routing, captures user input, and uses Framer Motion for fluid animations.
- **Backend:** Node.js and Express handle high-concurrency API management. It processes document uploads, manages the RAG index, enforces authentication, and orchestrates calls to the LLM.
- **Database:** PostgreSQL stores user credentials, document metadata, and application state. A JSONB column is utilized for flexible, schema-less state storage.
- **RAG Engine:** A custom in-memory TF-IDF index parses uploaded PDFs and DOCX files, indexing chunks for rapid retrieval based on cosine similarity.
- **AI Provider:** The Groq API provides a zero-cost tier with ultra-fast LPU inference, running Meta's Llama 3 pre-trained models enhanced with RAG instead of requiring expensive fine-tuning.

## 4. Multi-Agent Design

The Multi-Agent Architecture consists of three distinct agents that operate with unique system prompts. They share a synchronized Document Buffer extracted from user uploads, ensuring context consistency across the platform.

### Planner Agent

The Planner agent analyzes document structure to generate a chronological study roadmap. It utilizes user profile inputs—such as Grade/Year, Study Goal, and Daily Hours Goal—combined with extracted document topics to map out feasible study sessions and deadlines.

### Tutor Agent

The Tutor agent provides Socratic explanations, analogies, and answers specific student queries. In the current implementation, the Tutor operates in a strict document-only mode with no offline predefined knowledge. It relies entirely on the RAG pipeline to source answers, ensuring strict adherence to the provided academic material.

### Evaluator Agent

The Evaluator agent serves as the knowledge validation layer, bridging the gap between passive reading material and active recall. It validates knowledge through structured testing and feedback loops, generating real-time scoring and "Explain Why" feedback for every incorrect answer.

## 5. Detailed Implementation

### Authentication and Authorization

Authentication utilizes stateless JSON Web Tokens (JWT) and bcrypt hashing for secure user sessions. Bcrypt hashing ensures passwords are never stored in plain text. During the registration flow, the system collects essential profile fields (Name, Grade/Year, Study Goal, Daily Hours Goal) to feed into the Planner agent's context window.

### Data Model and Persistence Strategy

Application state persistence transitioned from a volatile `localStorage` model to a per-user server persistence model in PostgreSQL to ensure continuity across devices.

- `users`: Stores credentials and profile data.
- `user_documents`: Stores metadata regarding uploaded files. Documents are strictly user-scoped and stored physically on the server at `server/uploads/<userId>/...`. Strict ownership checks are enforced at the API level.
- `user_app_state`: Utilizes a single PostgreSQL column (JSONB) to store complex nested study sessions. This allows for faster development and state updates without requiring complex relational joins for frontend rendering.

### Document Ingestion and Indexing Pipeline

Uploaded files are processed sequentially on the Node.js server. PDFs are parsed via the `pdf-parse` library, and DOCX files are processed via `mammoth`. The extracted text is broken into uniform chunks. The RAG pipeline relies on cosine similarity, calculated as `similarity = (A · B) / (‖A‖ ‖B‖)`, ensuring the model retrieves and answers only from the uploaded document chunks.

### Tutor Request Lifecycle

When a user interacts with the Tutor, they utilize a document selector in the chat interface. The selected `documentId` is sent to the backend, and retrieval is scoped exclusively to that document's index. The system prompt explicitly instructs the model to refuse to answer queries when the information is unsupported by the retrieved document context.

### Planner Generation/Insight Flow

The Planner ingests the user's daily hour goals and the topic list extracted from the documents. It formats a structured JSON response representing study blocks, which the React frontend parses and renders into a visual, interactive schedule.

### Evaluator Quiz Generation and Scoring Flow

The Evaluator utilizes two distinct question sources. First, it queries a built-in question bank containing over 100 hardcoded multiple-choice questions across 6 core computer science subjects. Second, it facilitates AI-generated quizzes where the LLM creates unique questions directly from the RAG-retrieved context based on the user's own notes.

## 6. API and Data Flow

### Key Endpoints

- `POST /api/auth/register`: Accepts credentials and profile fields, returns JWT.
- `POST /api/auth/login`: Validates bcrypt hash, returns JWT.
- `POST /api/documents/upload`: Multipart form upload; handles parsing, chunking, and indexing.
- `GET /api/documents`: Returns a list of `documentId`s and metadata owned by the authenticated user.
- `POST /api/tutor/chat`: Accepts `message` and `documentId`, returns strictly grounded LLM response.
- `GET /api/health`: Backend health endpoint that reports server status, model info, and database readiness.

### Tutor Chat Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant React UI
    participant Express API
    participant Postgres DB
    participant Custom RAG
    participant Groq API

    User->>React UI: Types question & selects Document
    React UI->>Express API: POST /api/tutor/chat {msg, docId, JWT}
    Express API->>Postgres DB: Verify Ownership(userId, docId)
    Postgres DB-->>Express API: Ownership Confirmed
    Express API->>Custom RAG: TF-IDF Search(msg, docId)
    Custom RAG-->>Express API: Top-K Relevant Text Chunks
    Express API->>Groq API: POST Chat Completion (Strict Prompt + Chunks + Msg)
    Groq API-->>Express API: JSON Response (Llama 3 inference)
    Express API-->>React UI: Returns {reply}
    React UI-->>User: Displays Tutor Answer
```

## 7. Technical Decisions and Trade-offs

### Custom TF-IDF vs. Vector Databases

The team opted for a custom in-memory vector store, intentionally eliminating external dependencies like Pinecone. While this drastically reduces cloud infrastructure costs and simplifies local deployment, the trade-off is memory scalability. The in-memory vector store must re-index from the disk upon server restart, which could introduce latency as the user base scales.

### Stateless JWT Authentication

JWT keeps the backend highly scalable and session-free. This architectural choice avoids database lookups for session validation on every HTTP request, trading the ability to instantly revoke a specific active session for significantly improved API latency and reduced database load.

### PostgreSQL JSONB State Management

Using PostgreSQL with JSONB allows for flexible, schema-less state storage. This choice accommodates the rapid iteration of complex nested study sessions during the development lifecycle without requiring constant database migrations. The trade-off is a reduction in rigid relational query performance, which is an acceptable compromise given the application's current read/write patterns.

### Groq API Integration

The platform utilizes the Groq API over competitors like OpenAI to leverage near-zero latency and a zero-cost tier, which is essential for a student-focused, bootstrapped project. The combination of Vite's Hot Module Replacement (HMR) and Groq's Language Processing Units (LPUs) delivers an inference speed of 500+ tokens per second.

## 8. Testing and Validation

- **Functional Validation:** Document upload parsing (PDF/DOCX), JWT token issuance/rejection, user document isolation, and JSONB state serialization have been functionally tested.
- **Performance:** Inference speeds are actively evaluated at 500+ tokens/second via the Groq provider.
- **Known Gaps:** User retention metrics, large-scale concurrent load testing, and exact recall/precision percentage rates of the custom TF-IDF implementation are not evaluated in the current implementation.

## 9. Security, Privacy, and Reliability Considerations

- **User Data Isolation:** Documents are strictly segregated and stored in isolated directories (`server/uploads/<userId>/...`).
- **Document Ownership Checks:** Every API interaction involving a document verifies that the requesting JWT's `userId` matches the `userId` in the `user_documents` table before execution.
- **Error Handling:** The system prompt includes strict system instructions and JSON output formatting constraints for seamless frontend integration. If the LLM output violates the expected JSON schema, the backend actively catches and handles the parse error to prevent application crashes.

## 10. Limitations

- The custom in-memory vector store re-indexes from disk on restart. While this ensures data persistence, this approach will eventually face memory exhaustion limits as the concurrent user base and document volume grow.
- Because the Tutor is strictly bound to the document content to prevent hallucinations, it cannot answer external or tangential questions, which may temporarily frustrate users expecting a general-purpose AI chatbot.

## 11. Future Work

- **Infrastructure Upgrade:** Migration from the custom in-memory TF-IDF index to a dedicated, persistent vector database (e.g., pgvector or a managed service) to support larger document scales without memory bottlenecks.
- **Advanced RAG Capabilities:** Implementation of advanced RAG techniques, such as semantic chunking or hybrid search (combining keyword and vector search), to improve context retrieval accuracy beyond standard TF-IDF limitations.
- **Analytics Dashboard:** Development of a unified frontend dashboard to visualize Evaluator quiz scores and study consistency over time.

## 12. Conclusion

LetsStudyAI successfully demonstrates the application of a multi-agent LLM architecture to solve specific academic workflow challenges. By utilizing a highly cost-effective technology stack (Groq, Llama 3, custom TF-IDF RAG) and a secure, stateful PostgreSQL backend, the application provides a highly performant, context-aware study environment. The strict document grounding ensures that the AI serves as a reliable, verifiable academic tool rather than a generic text generator, directly fulfilling the core objectives of the project.

## 13. Appendix

### Setup Instructions Summary

1. Initialize PostgreSQL (Docker-based Postgres setup is fully supported for local development).
2. Configure `.env` files with the necessary database credentials, Groq API keys, and JWT secrets.
3. Run `npm install` in both the `/client` and `/server` directories to install dependencies.
4. Start the backend server (`npm run dev` in `/server`) and the frontend client (`npm run dev` in `/client`).

### Dependency Summary

- **Frontend:** React 19, Vite, Framer Motion.
- **Backend:** Node.js, Express, jsonwebtoken, bcrypt, pdf-parse, mammoth.
- **Database:** PostgreSQL (pg module).

---

**Contribution Summary:** This project, developed by Diwakar Mahato Sudi, Pankaj Bhatta, Ranjan Lamichhane, and Aadarsh Aaryal for CSCI 4083, represents a cohesive, full-stack engineering effort. The team successfully integrated modern frontend frameworks, secure backend REST APIs, and custom RAG implementations interfacing with state-of-the-art LLMs via the Groq platform to deliver a fully functional, multi-agent educational application.
