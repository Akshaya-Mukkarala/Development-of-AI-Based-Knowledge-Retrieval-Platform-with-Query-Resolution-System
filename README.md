# Development-of-AI-Based-Knowledge-Retrieval-Platform-with-Query-Resolution-System
# IntelliQuery — AI-Powered Document & Data Assistant

> A unified workspace for asking questions across documents and exploring CSV data with AI-assisted workflows.

IntelliQuery is a full-stack application built with **FastAPI** and **React + Vite**. It brings document search, source-backed question answering, structured CSV analysis, conversation history, and WhatsApp connectivity into one authenticated workspace.

## Contents

- [Demo](#demo)
- [Why IntelliQuery](#why-intelliquery)
- [Highlights](#highlights)
- [How the System Works](#how-the-system-works)
- [Technology Used](#technology-used)
- [Repository Layout](#repository-layout)
- [Getting Started](#getting-started)
- [API Guide](#api-guide)
- [Environment Settings](#environment-settings)
- [Quality Checks](#quality-checks)
- [Deployment](#deployment)
- [Security and Data Privacy](#security-and-data-privacy)
- [Current Constraints and Planned Work](#current-constraints-and-planned-work)
- [Screenshots](#screenshots)
- [License and Contributions](#license-and-contributions)

## Demo

### Project Walkthrough


## Demo

### Project Walkthrough

## Demo Video

Watch the recorded IntelliQuery project demonstration:

[▶ Watch IntelliQuery Demo](https://drive.google.com/file/d/1_PddJBJV5c8jQv0sm7hMz8eycNPOWEE-/view)

### Hosted Backend

| Resource | Address |
|---|---|
| Backend Service | [Open Backend](https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/) |
| Health Check | [Check API Health](https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/health) |
### Hosted Backend

| Resource | Address |
|---|---|
| Backend service | https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/ |
| Health check | https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/health |
| Interactive API documentation | https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/docs |

## Why IntelliQuery

Useful information is often split between files containing written content and spreadsheets containing numerical records. Switching between separate tools makes it harder to investigate a question from both sources.

IntelliQuery provides a single workspace for:

- Asking natural-language questions about uploaded documents.
- Viewing answers supported by retrieved document passages and citations.
- Running repeatable calculations and summaries on CSV files.
- Keeping related questions together in named conversations.
- Accessing selected workflows through WhatsApp.

The platform is intended for students, analysts, research groups, and teams working with private documents or tabular datasets.

## Highlights

### 1. Accounts and Session Management

- Account creation and credential-based sign-in.
- JWT bearer-token authentication.
- Argon2 password hashing.
- OTP-based password recovery and authenticated password changes.
- Session invalidation after password changes or a revoke-all-sessions request.
- Profile details, avatar upload, and notification preferences.

### 2. Document Question Answering

- Accepts PDF, DOCX, TXT, Markdown, and CSV files.
- Extracts and cleans text using format-specific readers.
- Splits content into overlapping chunks before embedding.
- Creates 768-dimensional embeddings with Cloudflare Workers AI.
- Uses FAISS similarity search to retrieve relevant passages.
- Returns answers with source citations.
- Detects duplicate file content using SHA-256 fingerprints.
- Restricts documents and retrieval results to the signed-in account.

### 3. CSV Exploration and Analytics

CSV questions use a separate data-analysis workflow rather than relying on free-form arithmetic from a language model.

Supported operations include:

- Dataset profile, row and column counts.
- Missing-value, duplicate-row, and unique-value checks.
- Mean, median, sum, minimum, maximum, variance, and standard deviation.
- Percentiles, counts, percentages, and value distributions.
- Filtering, grouping, correlation, and top/bottom rankings.
- Clarification when a question could refer to multiple columns.
- Markdown result tables and chart-ready breakdowns.

Calculations are carried out with pandas and NumPy, then checked and formatted before being returned.

### 4. Multi-Agent Query Workflow

The backend coordinates six specialist roles:

| Agent | Responsibility |
|---|---|
| Query Agent | Interprets the user's question and identifies its intent. |
| Retrieval Agent | Finds relevant document chunks using FAISS and ownership filters. |
| Clarification Agent | Detects unclear or underspecified requests. |
| Memory Agent | Stores and retrieves conversation turns. |
| Structured Data Agent | Plans, executes, validates, and formats CSV analysis. |
| Response Agent | Produces the final response using retrieved evidence and configured LLM providers. |

Google Gemini is the default answer-generation provider. Groq can be configured as a fallback.

### 5. WhatsApp Connection

- Generates one-time account-linking codes.
- Supports Meta webhook verification and request-signature validation.
- Accepts text messages, supported document attachments, and voice notes.
- Transcribes incoming audio through the configured Gemini transcription model.
- Associates incoming activity with the linked IntelliQuery account.
- Tracks failed deliveries and supports retry or dismissal actions.
- Encrypts retry payloads when the retry-encryption key is configured.

### 6. Workspace Experience

The frontend includes Overview, Chat Workspace, Documents, Analytics, Agent Monitor, WhatsApp, Profile, Settings, and Help views.

Additional interface features include conversation management, document selection, responsive navigation, voice input and speech output, CSV charts, toast notifications, light/dark/system themes, and comfortable/compact display density.

## How the System Works

### 1. Document Processing Path

```text
User uploads a file
        |
        v
File type and size validation
        |
        v
SHA-256 duplicate check
        |
        v
Text extraction and cleanup
        |
        v
Overlapping text chunk creation
        |
        v
Cloudflare Workers AI embeddings
        |
        v
FAISS index + chunk metadata
        |
        v
User-scoped semantic retrieval
        |
        v
LLM response with source citations
```

### 2. CSV Analysis Path

```text
User asks a data question
        |
        v
CSV schema inspection
        |
        v
Question planning
        |
        v
Pandas / NumPy calculation
        |
        v
Result validation
        |
        v
Formatted answer and table/chart data
```

### 3. System Architecture
                  INTELLIQUERY SYSTEM
                         |
                         v
                    USER INPUT
                         |
                         v
              REACT + VITE FRONTEND
                         |
                         v
                 FASTAPI BACKEND
                         |
                         v
              MULTI-AGENT ORCHESTRATOR
                         |
       +-----------------+------------------+
       |                 |                  |
       v                 v                  v
   QUERY AGENT     RETRIEVAL AGENT    CLARIFICATION AGENT
       |                 |                  |
       v                 v                  v
  Query Analysis    FAISS Vector       Query Refinement
                    Database
       |
       +-----------------+------------------+
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      MEMORY AGENT  STRUCTURED DATA   RESPONSE AGENT
                         AGENT
          |              |              |
          v              v              v
      SQL DATABASE   PANDAS & NUMPY   GEMINI / GROQ
                         |              |
                         v              v
                   CSV ANALYSIS    ANSWER GENERATION
                         |              |
                         +------+-------+
                                |
                                v
                    GROUNDED RESPONSE
                     WITH CITATIONS
                                |
                                v
                       USER INTERFACE
                                |
                                v
                          FINAL OUTPUT

The system follows a layered architecture in which the React frontend communicates with the FastAPI backend through HTTPS and REST API requests.

**Frontend Layer**
- React and Vite provide the user interface.
- Users upload documents, ask questions, explore CSV data, and manage conversations.
- The frontend displays answers, citations, analytics, and charts.

**Backend Layer**
- FastAPI handles incoming requests and API routing.
- Authentication and security services validate users and sessions.
- The multi-agent orchestrator coordinates the six specialist agents.
- Document ingestion handles file validation, extraction, cleaning, and chunking.

**AI and Processing Layer**
- QueryAgent identifies the user's intent.
- ClarificationAgent checks whether more information is needed.
- RetrievalAgent searches relevant document chunks.
- StructuredDataAgent performs CSV calculations using pandas and NumPy.
- MemoryAgent manages conversation context.
- ResponseAgent generates the final answer using Gemini or the configured Groq fallback.

**Storage Layer**
- SQLAlchemy manages application records and conversation history.
- FAISS stores vector indexes for semantic document retrieval.
- JSON metadata stores information associated with document chunks.
- Uploaded and processed files are maintained in the configured storage locations.

**External Services**
- Cloudflare Workers AI generates document embeddings.
- Google Gemini and Groq provide language-model capabilities.
- Meta WhatsApp Cloud API supports WhatsApp integration.
- Resend and MSG91 can be configured for OTP delivery.

### 4. Main Request Flow

1. The user interacts with the React + Vite frontend and sends a request to the FastAPI backend.
2. The QueryAgent identifies the query intent and topic.
3. The ClarificationAgent checks whether the request is ambiguous or needs more detail.
4. For document questions, the RetrievalAgent searches the user's relevant FAISS-indexed document chunks. For CSV questions, the StructuredDataAgent plans and runs the required pandas/NumPy analysis.
5. The MemoryAgent maintains conversation context and ordered turns.
6. The ResponseAgent prepares a grounded response using Gemini, with Groq configured as a fallback, and includes document citations when applicable.
7. The backend returns the answer or structured result to the frontend.

The React client communicates with the FastAPI service. The backend also handles authentication, file ingestion, retrieval, structured analytics, conversation persistence, and WhatsApp webhooks. SQLAlchemy stores application records, while FAISS and its metadata files support semantic document search.

## Technology Used

| Area | Main Tools |
|---|---|
| Frontend | React, React DOM, Vite, react-markdown, remark-gfm |
| Backend | Python 3.12, FastAPI, Uvicorn, Pydantic |
| Database | SQLAlchemy 2.x, SQLite by default, PostgreSQL support |
| Language Models | Google Gemini, optional Groq fallback |
| Embeddings | Cloudflare Workers AI — `@cf/baai/bge-base-en-v1.5` |
| Vector Retrieval | FAISS CPU, `IndexFlatIP`, JSON metadata |
| File Handling | pypdf, python-docx |
| Data Analysis | pandas, NumPy |
| Authentication | PyJWT, Argon2 via pwdlib |
| Security and Messaging | cryptography/Fernet, Resend, MSG91, Meta WhatsApp Cloud API |
| Testing and Deployment | pytest, Docker, Docker Compose, Render, static frontend hosting |

## Repository Layout

```text
ai-query-resolution-system/
├── analytics/                  # Query logging and feedback utilities
├── backend/
│   ├── agents/                 # AI agents and transcription workflow
│   │   └── structured_data/    # CSV planning, calculations and validation
│   ├── api/                    # FastAPI route modules
│   ├── database/               # SQLAlchemy setup and startup migrations
│   ├── embeddings/             # Cloudflare embedding client
│   ├── ingestion/              # File readers, cleaning and chunking
│   ├── orchestration/          # Multi-agent coordinator
│   ├── retrieval/              # FAISS search and filtering
│   ├── schemas/                # Pydantic schemas
│   ├── security/               # Authentication and OTP services
│   ├── services/               # Citation and confidence helpers
│   ├── vectorstore/            # Vector-store utilities
│   ├── config.py
│   └── main.py
├── data/
│   ├── processed/
│   └── sample_documents/
├── deploy/
│   ├── aws/
│   └── Dockerfile
├── docs/                       # Diagrams, API contracts and reports
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── utils/
│   ├── index.html
│   └── package.json
├── scripts/                    # Maintenance and index utilities
├── storage/                    # Runtime database and vector files
├── tests/                      # Backend and integration tests
├── .env.example
├── .gitignore
├── docker-compose.yml
├── requirements.txt
└── README.md
```

Runtime data such as uploaded documents, local databases, generated indexes, and secrets should not be committed to Git.

## Getting Started

### Prerequisites

- Python 3.12
- Node.js and npm
- Git
- API credentials for the AI services you plan to use

### 1. Download the Repository

```powershell
cd Development-of-AI-Based-Knowledge-Retrieval-Platform-with-Query-Resolution-System
```

### 2. Prepare the Backend Environment

Run these commands from the repository root in PowerShell:

```powershell
py -3.12 -m venv .venv312
.\.venv312\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Add Environment Configuration

Create a local environment file from the example:

```powershell
Copy-Item .env.example .env
```

Add the credentials needed for the features you want to run. At minimum:

- `JWT_SECRET_KEY` is required to start the API.
- `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` are needed for document embedding and retrieval.
- `GEMINI_API_KEY` or `GROQ_API_KEY` is needed for answer generation.
- Resend or MSG91 credentials are needed for live email or SMS OTP delivery.
- Meta WhatsApp credentials and webhook registration are needed for live WhatsApp workflows.

Use your own values. Do not place real credentials in source code or commit the `.env` file.

### 4. Start the Backend

From the repository root:

```powershell
.\.venv312\Scripts\python.exe -m uvicorn backend.main:app --reload
```

The API should be available at:

- API: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

The application initializes the SQLite database and its built-in startup migrations when FastAPI starts.

### 5. Start the Frontend

Open another terminal:

```powershell
cd frontend
npm install
npm run dev
```

Vite normally serves the application at http://localhost:5173.

The frontend reads `VITE_API_BASE_URL` from its environment. If it is not set, the client defaults to `http://127.0.0.1:8000`.

### 6. Create a Production Frontend Build

```powershell
cd frontend
npm run build
```

The generated static files are placed in `frontend/dist`.

## API Reference

IntelliQuery provides REST API endpoints for authentication, profile management, document processing, AI queries, analytics, conversations, and WhatsApp integration.

**Access Types:**
- **Public:** No authentication required.
- **JWT:** Requires a valid user access token.
- **Action Token:** Requires a temporary token generated during a specific authentication process.
- **Meta Verification:** Used by Meta to verify the WhatsApp webhook.

### 1. General API

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/` | Public | Displays basic API information |
| GET | `/health` | Public | Checks whether the backend is running |

### 2. Authentication and Session Management

Handles account registration, login, password recovery, and session security.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/signup` | Public | Registers a new user |
| POST | `/api/auth/login` | Public | Authenticates a user and returns a JWT |
| GET | `/api/auth/me` | JWT | Retrieves the logged-in user's details |
| POST | `/api/auth/sessions/revoke-all` | JWT | Revokes existing sessions |
| POST | `/api/auth/password/forgot/request` | Public | Requests a password-reset OTP |
| POST | `/api/auth/password/forgot/verify` | Public | Verifies the password-reset OTP |
| POST | `/api/auth/password/forgot/reset` | Action Token | Resets the forgotten password |
| POST | `/api/auth/password/change/request` | JWT | Requests an OTP to change the password |
| POST | `/api/auth/password/change/verify` | JWT | Verifies the password-change OTP |
| POST | `/api/auth/password/change/confirm` | JWT + Action Token | Confirms the new password |

### 3. User Profile Management

Allows users to manage their personal information, notification preferences, and profile image.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/profile` | JWT | Retrieves profile details and notification settings |
| PATCH | `/api/profile` | JWT | Updates profile information |
| PATCH | `/api/profile/notifications` | JWT | Updates notification preferences |
| POST | `/api/profile/avatar` | JWT | Uploads a profile image |
| GET | `/api/profile/avatar` | JWT | Retrieves the profile image |
| DELETE | `/api/profile/avatar` | JWT | Deletes the profile image |

### 4. Document Processing, AI Queries and Analytics

Supports document uploads, document retrieval, AI-powered question answering, usage statistics, and feedback.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/upload` | JWT | Uploads and processes a document for indexing |
| GET | `/api/documents` | JWT | Lists the user's uploaded documents |
| GET | `/api/documents/{document_id}` | JWT | Retrieves document information |
| DELETE | `/api/documents/{document_id}` | JWT | Deletes a document and its associated index data |
| POST | `/api/query` | JWT | Processes a question through the AI query workflow |
| GET | `/api/analytics/summary` | JWT | Retrieves workspace usage statistics |
| POST | `/api/feedback` | JWT | Submits a rating and optional feedback comment |

### 5. Conversation Management

Allows users to create, view, rename, clear, and delete conversations.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/conversations` | JWT | Lists conversations |
| POST | `/api/conversations` | JWT | Creates a new conversation |
| PATCH | `/api/conversations/{conversation_id}` | JWT | Renames a conversation |
| POST | `/api/conversations/{conversation_id}/clear` | JWT | Clears conversation messages |
| DELETE | `/api/conversations/{conversation_id}` | JWT | Deletes a conversation |
| GET | `/api/history/{conversation_id}` | JWT | Retrieves conversation history |

### 6. WhatsApp Integration

Provides account linking, connection status, message retry management, and Meta webhook communication.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/whatsapp/status` | JWT | Checks WhatsApp connection and delivery status |
| POST | `/api/whatsapp/link-code` | JWT | Generates an account-linking code |
| DELETE | `/api/whatsapp/link` | JWT | Disconnects the WhatsApp account |
| POST | `/api/whatsapp/retry/{message_id}` | JWT | Retries an eligible failed message |
| DELETE | `/api/whatsapp/retry/{message_id}` | JWT | Dismisses a failed message |
| GET | `/api/whatsapp/webhook` | Meta Verification | Verifies the Meta webhook |
| POST | `/api/whatsapp/webhook` | Meta Signature | Receives WhatsApp events |

---

## Environment Configuration

IntelliQuery uses environment variables to configure API credentials, AI services, database connections, file storage, authentication, and external integrations.

Create a `.env` file in the appropriate backend configuration location and add the required values.

**Important:** Never upload your actual `.env` file, API keys, passwords, or secret tokens to GitHub.

### 1. Authentication and Security

| Variable | Purpose | Requirement |
|---|---|---|
| `JWT_SECRET_KEY` | Secures JWT tokens and provides the fallback OTP key | Required |
| `OTP_SECRET_KEY` | Provides a separate secret for OTP security | Optional |

### 2. AI Models and Embeddings

| Variable | Purpose | Requirement |
|---|---|---|
| `CLOUDFLARE_ACCOUNT_ID` | Identifies the Cloudflare account used for embeddings | Required for RAG |
| `CLOUDFLARE_API_TOKEN` | Authorizes Cloudflare embedding requests | Required for RAG |
| `GEMINI_API_KEY` | Enables Gemini AI responses and transcription | Required unless Groq is configured for chat |
| `GEMINI_MODEL` | Specifies the Gemini response model | Optional |
| `GEMINI_TRANSCRIPTION_MODEL` | Specifies the audio transcription model | Optional |
| `GROQ_API_KEY` | Enables Groq as an alternative AI provider | Optional |
| `GROQ_MODEL` | Specifies the Groq model | Optional |
| `LLM_PROVIDER` | Stores the configured AI provider setting | Optional |

### 3. Database and File Storage

| Variable | Purpose | Requirement |
|---|---|---|
| `DATABASE_URL` | Defines the SQLAlchemy database connection | Optional; SQLite is the default |
| `APP_DATA_DIR` | Defines where uploaded and processed files are stored | Optional |
| `APP_STORAGE_DIR` | Defines database and vector-storage locations | Optional |

### 4. Frontend and Backend Communication

| Variable | Purpose | Requirement |
|---|---|---|
| `CORS_ORIGINS` | Defines which frontend origins can access the backend | Optional |
| `VITE_API_BASE_URL` | Specifies the backend API URL used by the frontend | Optional |

### 5. Document Processing and Retrieval

| Variable | Purpose | Default / Requirement |
|---|---|---|
| `MAX_UPLOAD_SIZE_MB` | Sets the maximum document upload size | 15 MB |
| `CHUNK_SIZE` | Defines the number of characters in each text chunk | 800 |
| `CHUNK_OVERLAP` | Defines the overlap between consecutive chunks | 120 |
| `RETRIEVAL_MIN_SCORE` | Sets the minimum retrieval similarity score | 0.30 |

### 6. Email and SMS OTP Services

| Variable | Purpose | Requirement |
|---|---|---|
| `RESEND_API_KEY` | Connects the Resend email service | Required for Resend email OTP |
| `RESEND_FROM_EMAIL` | Defines the verified sender email address | Required for Resend email OTP |
| `MSG91_AUTH_KEY` | Authenticates requests to MSG91 | Required for MSG91 SMS OTP |
| `MSG91_OTP_TEMPLATE_ID` | Identifies the approved SMS OTP template | Required for MSG91 SMS OTP |

### 7. WhatsApp Business Integration

| Variable | Purpose | Requirement |
|---|---|---|
| `WHATSAPP_VERIFY_TOKEN` | Verifies Meta webhook configuration | Required for webhook verification |
| `WHATSAPP_ACCESS_TOKEN` | Authorizes WhatsApp Business API requests | Required |
| `WHATSAPP_PHONE_NUMBER_ID` | Identifies the connected WhatsApp Business number | Required |
| `WHATSAPP_APP_SECRET` | Validates incoming webhook signatures | Required for signature validation |
| `WHATSAPP_API_VERSION` | Specifies the Meta Graph API version | Optional; default `v27.0` |
| `WHATSAPP_RETRY_ENCRYPTION_KEY` | Encrypts stored WhatsApp retry payloads | Optional |

**Configuration Note:** Optional variables use application defaults or fallback settings where supported. Set only the integrations you actually use. The exact required values depend on the selected service and deployment configuration.

## Quality Checks

### Backend Tests

Run from the repository root with the Python environment activated:

```powershell
python -m pytest -q
```

On Windows, if the native FAISS extension has trouble loading under another Python interpreter, run:

```powershell
.\.venv312\Scripts\python.exe -m pytest -q
```

The test suite covers authentication and OTP handling, account isolation, document parsing and chunking, indexing and retrieval, CSV analytics, agent behavior, API routes, and WhatsApp webhook/retry workflows.

### Frontend Build Check

```powershell
cd frontend
npm run build
```

Run both checks before submitting changes.

## Deployment

### Backend Service

The repository contains a Dockerfile and Docker Compose configuration. The backend is also hosted on Render:

- Service: https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/
- Health endpoint: https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/health
- API reference: https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/docs
- WhatsApp callback: `https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/api/whatsapp/webhook`

For a persistent cloud deployment:

1. Attach persistent storage for uploaded files, generated indexes, metadata, and avatars.
2. Set `APP_DATA_DIR` and `APP_STORAGE_DIR` to locations on that storage.
3. Configure `DATABASE_URL` for a managed PostgreSQL instance if required.
4. Set `/health` as the service health-check path.
5. Add the required API keys and secrets through the hosting dashboard.
6. Set `CORS_ORIGINS` to the exact deployed frontend origin.

### Frontend Hosting

For Vercel or another static hosting provider:

- Root directory: `frontend`
- Build command: `npm run build`
- Output directory: `dist`
- Build environment variable:

```text
VITE_API_BASE_URL=https://ai-powered-intelligent-query-resolution-cgeo.onrender.com
```

The AWS folder is currently a placeholder and should not be treated as a completed deployment configuration.

## Security and Data Privacy

Security controls included in the implementation:

- Passwords are hashed using Argon2id.
- JWTs have a limited lifetime and authenticated requests check account status and token version.
- OTP values are stored as keyed digests rather than plain text; expiry, resend cooldowns, request limits, and verification-attempt limits are enforced.
- Document access, retrieval, deletion, conversation history, analytics, avatars, and WhatsApp retry operations are scoped to the authenticated account.
- Upload types and file sizes are checked; avatar file signatures are validated.
- WhatsApp webhook signatures are checked when the app secret is configured.
- Retry payloads can be encrypted with Fernet.
- Local secrets, uploaded files, databases, and generated vector files are excluded from version control.

Do not share `.env` files, API tokens, database credentials, or private user documents.

## Current Constraints and Planned Work

### Configuration-Dependent Capabilities

Some workflows require external credentials and service setup:

- Document embedding and semantic search require Cloudflare Workers AI access.
- AI answer generation requires Gemini or a configured Groq fallback.
- Live password OTP delivery requires Resend or MSG91.
- WhatsApp messaging requires Meta Cloud API credentials and a registered webhook.

### Known Implementation Boundaries

- Feedback submission currently acknowledges a valid rating/comment but does not persist feedback records.
- The analytics summary currently reports a feedback count of zero.
- AWS deployment files are not yet configured as a complete deployment setup.
- Production PostgreSQL schema evolution would benefit from dedicated Alembic migrations.

### Planned Enhancements

- Store feedback entries and display feedback trends in Analytics.
- Split frontend bundles to improve production loading performance.
- Add Alembic-based database migration management.
- Expand deployment automation and operational monitoring.

## Screenshots

Add current application screenshots to a folder such as `docs/screenshots/`, then reference them below.

```text
docs/
└── screenshots/
    ├── overview.png
    ├── chat-workspace.png
    ├── document-library.png
    └── analytics.png
```


## License and Contributions

This project is distributed under the **MIT License**. Refer to the `LICENSE` file for the full license text.

Contributions can be made through feature branches and pull requests.

Before opening a pull request:

1. Keep credentials, local databases, uploaded documents, and generated indexes out of Git.
2. Run the backend test suite.
3. Build the frontend.
4. Describe the purpose and scope of the change in the pull request.

---

**IntelliQuery** — one workspace for document-grounded answers and structured data exploration.