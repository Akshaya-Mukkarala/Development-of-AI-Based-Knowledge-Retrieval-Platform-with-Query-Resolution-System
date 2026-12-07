# IntelliQuery --- AI-Powered Document & Data Assistant

> A unified workspace for asking questions across documents and
> exploring CSV data with AI-assisted workflows.

IntelliQuery is a full-stack application built with **FastAPI** and
**React + Vite**. It brings document search, source-backed question
answering, structured CSV analysis, conversation history, and WhatsApp
connectivity into one authenticated workspace.

## Contents

-   [Demo](#demo)
-   [Why IntelliQuery](#why-intelliquery)
-   [Highlights](#highlights)
-   [How the System Works](#how-the-system-works)
-   [Technology Used](#technology-used)
-   [Repository Layout](#repository-layout)
-   [Getting Started](#getting-started)
-   [API Guide](#api-guide)
-   [Environment Settings](#environment-settings)
-   [Quality Checks](#quality-checks)
-   [Deployment](#deployment)
-   [Security and Data Privacy](#security-and-data-privacy)
-   [Current Constraints and Planned
    Work](#current-constraints-and-planned-work)
-   [Screenshots](#screenshots)
-   [License and Contributions](#license-and-contributions)

## Demo

### Project walkthrough

A recorded walkthrough is included with the project:

**[Watch the IntelliQuery demo](./IntelliQuery_Demo.mp4)**

Place `IntelliQuery_Demo.mp4` in the repository's top-level folder so
the link above works on GitHub. You can also add a YouTube or Google
Drive URL here if you host the video online.

### Hosted backend

  --------------------------------------------------------------------------------------------------------------
  Resource                            Address
  ----------------------------------- --------------------------------------------------------------------------
  Backend service                     https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/

  Health check                        https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/health

  Interactive API documentation       https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/docs
  --------------------------------------------------------------------------------------------------------------

## Why IntelliQuery

Useful information is often split between files containing written
content and spreadsheets containing numerical records. Switching between
separate tools makes it harder to investigate a question from both
sources.

IntelliQuery provides a single workspace for:

-   Asking natural-language questions about uploaded documents.
-   Viewing answers supported by retrieved document passages and
    citations.
-   Running repeatable calculations and summaries on CSV files.
-   Keeping related questions together in named conversations.
-   Accessing selected workflows through WhatsApp.

The platform is intended for students, analysts, research groups, and
teams working with private documents or tabular datasets.

## Highlights

### 1. Accounts and session management

-   Account creation and credential-based sign-in.
-   JWT bearer-token authentication.
-   Argon2 password hashing.
-   OTP-based password recovery and authenticated password changes.
-   Session invalidation after password changes or a revoke-all-sessions
    request.
-   Profile details, avatar upload, and notification preferences.

### 2. Document question answering

-   Accepts PDF, DOCX, TXT, Markdown, and CSV files.
-   Extracts and cleans text using format-specific readers.
-   Splits content into overlapping chunks before embedding.
-   Creates 768-dimensional embeddings with Cloudflare Workers AI.
-   Uses FAISS similarity search to retrieve relevant passages.
-   Returns answers with source citations.
-   Detects duplicate file content using SHA-256 fingerprints.
-   Restricts documents and retrieval results to the signed-in account.

### 3. CSV exploration and analytics

CSV questions use a separate data-analysis workflow rather than relying
on free-form arithmetic from a language model.

Supported operations include:

-   Dataset profile, row and column counts.
-   Missing-value, duplicate-row, and unique-value checks.
-   Mean, median, sum, minimum, maximum, variance, and standard
    deviation.
-   Percentiles, counts, percentages, and value distributions.
-   Filtering, grouping, correlation, and top/bottom rankings.
-   Clarification when a question could refer to multiple columns.
-   Markdown result tables and chart-ready breakdowns.

Calculations are carried out with pandas and NumPy, then checked and
formatted before being returned.

### 4. Multi-agent query workflow

The backend coordinates six specialist roles:

  -----------------------------------------------------------------------
  Agent                               Responsibility
  ----------------------------------- -----------------------------------
  Query Agent                         Interprets the user's question and
                                      identifies its intent.

  Retrieval Agent                     Finds relevant document chunks
                                      using FAISS and ownership filters.

  Clarification Agent                 Detects unclear or underspecified
                                      requests.

  Memory Agent                        Stores and retrieves conversation
                                      turns.

  Structured Data Agent               Plans, executes, validates, and
                                      formats CSV analysis.

  Response Agent                      Produces the final response using
                                      retrieved evidence and configured
                                      LLM providers.
  -----------------------------------------------------------------------

Google Gemini is the default answer-generation provider. Groq can be
configured as a fallback.

### 5. WhatsApp connection

-   Generates one-time account-linking codes.
-   Supports Meta webhook verification and request-signature validation.
-   Accepts text messages, supported document attachments, and voice
    notes.
-   Transcribes incoming audio through the configured Gemini
    transcription model.
-   Associates incoming activity with the linked IntelliQuery account.
-   Tracks failed deliveries and supports retry or dismissal actions.
-   Encrypts retry payloads when the retry-encryption key is configured.

### 6. Workspace experience

The frontend includes Overview, Chat Workspace, Documents, Analytics,
Agent Monitor, WhatsApp, Profile, Settings, and Help views.

Additional interface features include conversation management, document
selection, responsive navigation, voice input and speech output, CSV
charts, toast notifications, light/dark/system themes, and
comfortable/compact display density.

## How the System Works
## Architecture 
<img width="1161" height="723" alt="image" src="https://github.com/user-attachments/assets/d4b4c736-5288-4844-82d0-75fb7d3e6e31" />


### Document processing path

``` text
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

### CSV analysis path

``` text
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

### System architecture

The diagram below shows how the frontend, FastAPI backend, six-agent
orchestration layer, data stores, and external AI services work together.

```mermaid
flowchart TB
    U[User] --> FE[React + Vite Frontend]
    FE -->|HTTPS / REST API| API[FastAPI Backend]

    subgraph Backend
        API --> AUTH[Authentication & API Routers]
        API --> ORCH[Multi-Agent Orchestrator]

        ORCH --> QA[QueryAgent<br/>Intent and topic understanding]
        ORCH --> RA[RetrievalAgent<br/>Document search]
        ORCH --> CA[ClarificationAgent<br/>Ambiguity checks]
        ORCH --> MA[MemoryAgent<br/>Conversation history]
        ORCH --> SDA[StructuredDataAgent<br/>CSV analysis]
        ORCH --> RSPA[ResponseAgent<br/>Grounded answer generation]

        RA --> VS[FAISS Vector Store]
        SDA --> DF[CSV Data Processing<br/>Pandas + NumPy]
        MA --> DB[(SQL Database<br/>Users and conversations)]
        AUTH --> DB
        API --> ING[Document Ingestion Pipeline]
        ING --> EMB[Text Extraction, Cleaning<br/>and Chunking]
        EMB --> CF[Cloudflare Workers AI<br/>768-D Embeddings]
        CF --> VS
        VS --> META[(Chunk Metadata)]
        RSPA --> LLM[Gemini API<br/>Groq fallback]
        API --> WA[WhatsApp Integration]
    end

    QA --> CA
    CA --> RA
    CA --> SDA
    RA --> RSPA
    SDA --> RSPA
    MA <--> ORCH
    RSPA --> OUT[Answer with citations<br/>or structured results]
    OUT --> FE
    WA <--> METAAPI[Meta WhatsApp Cloud API]
```

**Main request flow**

1. The user interacts with the React + Vite frontend and sends a request
   to the FastAPI backend.
2. The QueryAgent identifies the query intent and topic.
3. The ClarificationAgent checks whether the request is ambiguous or
   needs more detail.
4. For document questions, the RetrievalAgent searches the user's
   relevant FAISS-indexed document chunks. For CSV questions, the
   StructuredDataAgent plans and runs the required Pandas/NumPy analysis.
5. The MemoryAgent maintains conversation context and ordered turns.
6. The ResponseAgent prepares a grounded response using Gemini, with
   Groq configured as a fallback, and includes document citations when
   applicable.
7. The backend returns the answer or structured result to the frontend.

The React client communicates with the FastAPI service. The backend
also handles authentication, file ingestion, retrieval, structured
analytics, conversation persistence, and WhatsApp webhooks. SQLAlchemy
stores application records, while FAISS and its metadata files support
semantic document search.

## Technology Used

  -----------------------------------------------------------------------
  Area                                Main tools
  ----------------------------------- -----------------------------------
  Frontend                            React, React DOM, Vite,
                                      react-markdown, remark-gfm

  Backend                             Python 3.12, FastAPI, Uvicorn,
                                      Pydantic

  Database                            SQLAlchemy 2.x, SQLite by default,
                                      PostgreSQL support

  Language models                     Google Gemini, optional Groq
                                      fallback

  Embeddings                          Cloudflare Workers AI ---
                                      `@cf/baai/bge-base-en-v1.5`

  Vector retrieval                    FAISS CPU, `IndexFlatIP`, JSON
                                      metadata

  File handling                       pypdf, python-docx

  Data analysis                       pandas, NumPy

  Authentication                      PyJWT, Argon2 via pwdlib

  Security and messaging              cryptography/Fernet, Resend, MSG91,
                                      Meta WhatsApp Cloud API

  Testing and deployment              pytest, Docker, Docker Compose,
                                      Render, static frontend hosting
  -----------------------------------------------------------------------

## Repository Layout

``` text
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
│   ├── retrieval/               # FAISS search and filtering
│   ├── schemas/                 # Pydantic schemas
│   ├── security/                # Authentication and OTP services
│   ├── services/                # Citation and confidence helpers
│   ├── vectorstore/             # Vector-store utilities
│   ├── config.py
│   └── main.py
├── data/
│   ├── processed/
│   └── sample_documents/
├── deploy/
│   ├── aws/
│   └── Dockerfile
├── docs/                        # Diagrams, API contracts and reports
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── utils/
│   ├── index.html
│   └── package.json
├── scripts/                     # Maintenance and index utilities
├── storage/                     # Runtime database and vector files
├── tests/                       # Backend and integration tests
├── .env.example
├── .gitignore
├── docker-compose.yml
├── requirements.txt
└── README.md
```

Runtime data such as uploaded documents, local databases, generated
indexes, and secrets should not be committed to Git.

## Getting Started

### Prerequisites

-   Python 3.12
-   Node.js and npm
-   Git
-   API credentials for the AI services you plan to use

### 1. Download the repository

``` powershell
git clone https://github.com/Mukeshburdak/Development-of-AI-Based-Knowledge-Retrieval-Platform-with-Query-Resolution-System.git
cd Development-of-AI-Based-Knowledge-Retrieval-Platform-with-Query-Resolution-System
```

### 2. Prepare the backend environment

Run these commands from the repository root in PowerShell:

``` powershell
py -3.12 -m venv .venv312
.\.venv312\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Add environment configuration

Create a local environment file from the example:

``` powershell
Copy-Item .env.example .env
```

Add the credentials needed for the features you want to run. At minimum:

-   `JWT_SECRET_KEY` is required to start the API.
-   `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` are needed for
    document embedding and retrieval.
-   `GEMINI_API_KEY` or `GROQ_API_KEY` is needed for answer generation.
-   Resend or MSG91 credentials are needed for live email or SMS OTP
    delivery.
-   Meta WhatsApp credentials and webhook registration are needed for
    live WhatsApp workflows.

Use your own values. Do not place real credentials in source code or
commit the `.env` file.

### 4. Start the backend

From the repository root:

``` powershell
.\.venv312\Scripts\python.exe -m uvicorn backend.main:app --reload
```

The API should be available at:

-   API: http://127.0.0.1:8000
-   Swagger UI: http://127.0.0.1:8000/docs
-   Health check: http://127.0.0.1:8000/health

The application initializes the SQLite database and its built-in startup
migrations when FastAPI starts.

### 5. Start the frontend

Open another terminal:

``` powershell
cd frontend
npm install
npm run dev
```

Vite normally serves the application at http://localhost:5173.

The frontend reads `VITE_API_BASE_URL` from its environment. If it is
not set, the client defaults to `http://127.0.0.1:8000`.

### 6. Create a production frontend build

``` powershell
cd frontend
npm run build
```

The generated static files are placed in `frontend/dist`.

## API Guide

The interactive Swagger page at `/docs` lists request and response
schemas for the running backend.

### General

  Method   Endpoint    Access   Purpose
  -------- ----------- -------- ---------------------------
  GET      `/`         Public   Basic service information
  GET      `/health`   Public   Service health check

### Authentication and sessions

  -------------------------------------------------------------------------------------------
  Method            Endpoint                              Access            Purpose
  ----------------- ------------------------------------- ----------------- -----------------
  POST              `/api/auth/signup`                    Public            Create an account

  POST              `/api/auth/login`                     Public            Sign in and
                                                                            receive a JWT

  GET               `/api/auth/me`                        JWT               Read the current
                                                                            account

  POST              `/api/auth/sessions/revoke-all`       JWT               Revoke older
                                                                            sessions

  POST              `/api/auth/password/forgot/request`   Public            Request a
                                                                            password-reset
                                                                            OTP

  POST              `/api/auth/password/forgot/verify`    Public            Verify the reset
                                                                            OTP

  POST              `/api/auth/password/forgot/reset`     Action token      Set a replacement
                                                                            password

  POST              `/api/auth/password/change/request`   JWT               Request a
                                                                            password-change
                                                                            OTP

  POST              `/api/auth/password/change/verify`    JWT               Verify the change
                                                                            OTP

  POST              `/api/auth/password/change/confirm`   JWT + action      Confirm the new
                                                          token             password
  -------------------------------------------------------------------------------------------

### Profile

  ------------------------------------------------------------------------------------
  Method            Endpoint                       Access            Purpose
  ----------------- ------------------------------ ----------------- -----------------
  GET               `/api/profile`                 JWT               Read profile and
                                                                     notification
                                                                     settings

  PATCH             `/api/profile`                 JWT               Update profile
                                                                     fields

  PATCH             `/api/profile/notifications`   JWT               Save notification
                                                                     preferences

  POST              `/api/profile/avatar`          JWT               Upload a profile
                                                                     image

  GET               `/api/profile/avatar`          JWT               Retrieve the
                                                                     account avatar

  DELETE            `/api/profile/avatar`          JWT               Remove the avatar
  ------------------------------------------------------------------------------------

### Documents, queries and analytics

  --------------------------------------------------------------------------------------
  Method            Endpoint                         Access            Purpose
  ----------------- -------------------------------- ----------------- -----------------
  POST              `/api/upload`                    JWT               Upload, process
                                                                       and index a
                                                                       document

  GET               `/api/documents`                 JWT               List owned
                                                                       documents

  GET               `/api/documents/{document_id}`   JWT               Read document
                                                                       metadata

  DELETE            `/api/documents/{document_id}`   JWT               Delete an owned
                                                                       document and its
                                                                       index data

  POST              `/api/query`                     JWT               Run the query
                                                                       workflow

  GET               `/api/analytics/summary`         JWT               Retrieve
                                                                       workspace usage
                                                                       counts

  POST              `/api/feedback`                  JWT               Submit a query
                                                                       rating and
                                                                       optional comment
  --------------------------------------------------------------------------------------

### Conversations

  ----------------------------------------------------------------------------------------------------
  Method            Endpoint                                       Access            Purpose
  ----------------- ---------------------------------------------- ----------------- -----------------
  GET               `/api/conversations`                           JWT               List
                                                                                     conversations

  POST              `/api/conversations`                           JWT               Create a
                                                                                     conversation

  PATCH             `/api/conversations/{conversation_id}`         JWT               Rename a
                                                                                     conversation

  POST              `/api/conversations/{conversation_id}/clear`   JWT               Clear its
                                                                                     messages

  DELETE            `/api/conversations/{conversation_id}`         JWT               Delete a
                                                                                     conversation

  GET               `/api/history/{conversation_id}`               JWT               Read conversation
                                                                                     history
  ----------------------------------------------------------------------------------------------------

### WhatsApp

  ------------------------------------------------------------------------------------------
  Method            Endpoint                             Access            Purpose
  ----------------- ------------------------------------ ----------------- -----------------
  GET               `/api/whatsapp/status`               JWT               Check connection
                                                                           and delivery
                                                                           status

  POST              `/api/whatsapp/link-code`            JWT               Generate an
                                                                           account-linking
                                                                           code

  DELETE            `/api/whatsapp/link`                 JWT               Disconnect
                                                                           WhatsApp

  POST              `/api/whatsapp/retry/{message_id}`   JWT               Retry an eligible
                                                                           failed message

  DELETE            `/api/whatsapp/retry/{message_id}`   JWT               Dismiss a failed
                                                                           message

  GET               `/api/whatsapp/webhook`              Verify token      Meta webhook
                                                                           verification

  POST              `/api/whatsapp/webhook`              Meta signature    Receive WhatsApp
                                                                           events
  ------------------------------------------------------------------------------------------

## Environment Settings

The following table summarizes the main configuration keys. Keep actual
secrets in your local `.env` file or hosting provider's secret manager.

  ---------------------------------------------------------------------------------
  Variable                          What it configures      Requirement
  --------------------------------- ----------------------- -----------------------
  `JWT_SECRET_KEY`                  JWT signing and OTP     Required
                                    fallback key            

  `OTP_SECRET_KEY`                  Dedicated OTP HMAC key  Optional; falls back to
                                                            JWT key

  `CLOUDFLARE_ACCOUNT_ID`           Cloudflare account for  Required for RAG
                                    embeddings              

  `CLOUDFLARE_API_TOKEN`            Cloudflare API access   Required for RAG

  `GEMINI_API_KEY`                  Gemini responses and    Required unless Groq is
                                    transcription           configured for chat

  `GEMINI_MODEL`                    Response-generation     Optional; default
                                    model                   `gemini-2.5-flash`

  `GEMINI_TRANSCRIPTION_MODEL`      Audio transcription     Optional
                                    model                   

  `GROQ_API_KEY`                    Groq fallback access    Optional

  `GROQ_MODEL`                      Groq model name         Optional

  `LLM_PROVIDER`                    Informational provider  Optional
                                    setting                 

  `DATABASE_URL`                    SQLAlchemy database     Optional; SQLite by
                                    connection              default

  `CORS_ORIGINS`                    Allowed frontend        Optional
                                    origins                 

  `APP_DATA_DIR`                    Uploaded and processed  Optional
                                    file location           

  `APP_STORAGE_DIR`                 Database and            Optional
                                    vector-storage location 

  `MAX_UPLOAD_SIZE_MB`              Upload size limit       Optional; default 15

  `CHUNK_SIZE`                      Text chunk length       Optional; default 800

  `CHUNK_OVERLAP`                   Overlap between chunks  Optional; default 120

  `RETRIEVAL_MIN_SCORE`             Minimum retrieval score Optional; default 0.30

  `RESEND_API_KEY`                  Email OTP provider key  Needed for email OTP

  `RESEND_FROM_EMAIL`               Verified sender address Needed for email OTP

  `MSG91_AUTH_KEY`                  SMS OTP provider key    Needed for SMS OTP

  `MSG91_OTP_TEMPLATE_ID`           Approved MSG91 template Needed for SMS OTP

  `WHATSAPP_VERIFY_TOKEN`           Meta webhook            Needed for WhatsApp
                                    verification            

  `WHATSAPP_ACCESS_TOKEN`           Meta Graph API access   Needed for WhatsApp

  `WHATSAPP_PHONE_NUMBER_ID`        WhatsApp Business       Needed for WhatsApp
                                    number identifier       

  `WHATSAPP_APP_SECRET`             Webhook signature       Needed for signature
                                    validation              checks

  `WHATSAPP_API_VERSION`            Meta Graph API version  Optional; default
                                                            `v27.0`

  `WHATSAPP_RETRY_ENCRYPTION_KEY`   Fernet key for retry    Optional
                                    payloads                

  `VITE_API_BASE_URL`               Backend URL used by the Optional; local API by
                                    frontend                default
  ---------------------------------------------------------------------------------

## Quality Checks

### Backend tests

Run from the repository root with the Python environment activated:

``` powershell
python -m pytest -q
```

On Windows, if the native FAISS extension has trouble loading under
another Python interpreter, run:

``` powershell
.\.venv312\Scripts\python.exe -m pytest -q
```

The test suite covers authentication and OTP handling, account
isolation, document parsing and chunking, indexing and retrieval, CSV
analytics, agent behavior, API routes, and WhatsApp webhook/retry
workflows.

### Frontend build check

``` powershell
cd frontend
npm run build
```

Run both checks before submitting changes.

## Deployment

### Backend service

The repository contains a Dockerfile and Docker Compose configuration.
The backend is also hosted on Render:

-   Service:
    https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/
-   Health endpoint:
    https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/health
-   API reference:
    https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/docs
-   WhatsApp callback:
    `https://ai-powered-intelligent-query-resolution-cgeo.onrender.com/api/whatsapp/webhook`

For a persistent cloud deployment:

1.  Attach persistent storage for uploaded files, generated indexes,
    metadata, and avatars.
2.  Set `APP_DATA_DIR` and `APP_STORAGE_DIR` to locations on that
    storage.
3.  Configure `DATABASE_URL` for a managed PostgreSQL instance if
    required.
4.  Set `/health` as the service health-check path.
5.  Add the required API keys and secrets through the hosting dashboard.
6.  Set `CORS_ORIGINS` to the exact deployed frontend origin.

### Frontend hosting

For Vercel or another static hosting provider:

-   Root directory: `frontend`
-   Build command: `npm run build`
-   Output directory: `dist`
-   Build environment variable:
    `VITE_API_BASE_URL=https://ai-powered-intelligent-query-resolution-cgeo.onrender.com`

The AWS folder is currently a placeholder and should not be treated as a
completed deployment configuration.

## Security and Data Privacy

Security controls included in the implementation:

-   Passwords are hashed using Argon2id.
-   JWTs have a limited lifetime and authenticated requests check
    account status and token version.
-   OTP values are stored as keyed digests rather than plain text;
    expiry, resend cooldowns, request limits, and verification-attempt
    limits are enforced.
-   Document access, retrieval, deletion, conversation history,
    analytics, avatars, and WhatsApp retry operations are scoped to the
    authenticated account.
-   Upload types and file sizes are checked; avatar file signatures are
    validated.
-   WhatsApp webhook signatures are checked when the app secret is
    configured.
-   Retry payloads can be encrypted with Fernet.
-   Local secrets, uploaded files, databases, and generated vector files
    are excluded from version control.

Do not share `.env` files, API tokens, database credentials, or private
user documents.

## Current Constraints and Planned Work

### Configuration-dependent capabilities

Some workflows require external credentials and service setup:

-   Document embedding and semantic search require Cloudflare Workers AI
    access.
-   AI answer generation requires Gemini or a configured Groq fallback.
-   Live password OTP delivery requires Resend or MSG91.
-   WhatsApp messaging requires Meta Cloud API credentials and a
    registered webhook.

### Known implementation boundaries

-   Feedback submission currently acknowledges a valid rating/comment
    but does not persist feedback records.
-   The analytics summary currently reports a feedback count of zero.
-   AWS deployment files are not yet configured as a complete deployment
    setup.
-   Production PostgreSQL schema evolution would benefit from dedicated
    Alembic migrations.

### Planned enhancements

-   Store feedback entries and display feedback trends in Analytics.
-   Split frontend bundles to improve production loading performance.
-   Add Alembic-based database migration management.
-   Expand deployment automation and operational monitoring.

## Screenshots

Add current application screenshots to a folder such as
`docs/screenshots/`, then reference them below. No screenshot files were
included in the supplied project notes.

``` text
docs/
└── screenshots/
    ├── overview.png
    ├── chat-workspace.png
    ├── document-library.png
    └── analytics.png
```

Example Markdown image reference:

``` markdown
![IntelliQuery overview](docs/screenshots/overview.png)
```

## License and Contributions

This project is distributed under the **MIT License**. Refer to the
`LICENSE` file for the full license text.

Contributions can be made through feature branches and pull requests.

Before opening a pull request:

1.  Keep credentials, local databases, uploaded documents, and generated
    indexes out of Git.
2.  Run the backend test suite.
3.  Build the frontend.
4.  Describe the purpose and scope of the change in the pull request.

------------------------------------------------------------------------

**IntelliQuery** --- one workspace for document-grounded answers and
structured data exploration.
