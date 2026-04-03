# Voice-Agents


# Azure Voice Agent for Appointment Scheduling

An Azure-first voice agent for appointment scheduling with secure user authentication, database-backed persistence, and two supported voice architectures:

1. **Direct speech-to-speech** using Azure OpenAI Realtime.
2. **Speech-to-text -> LLM -> text-to-speech** using Azure AI Speech and Azure OpenAI.

This repository is designed for production-oriented implementations where authentication, business rules, scheduling integrity, and observability stay in the backend.

***

## Table of Contents

- [Overview](#overview)
- [Use Cases](#use-cases)
- [Architecture Options](#architecture-options)
  - [Option 1: Direct Audio Model](#option-1-direct-audio-model)
  - [Option 2: STT -> LLM -> TTS Pipeline](#option-2-stt---llm---tts-pipeline)
- [Azure Services](#azure-services)
- [Core Features](#core-features)
- [Authentication](#authentication)
- [Database Design](#database-design)
- [API Design](#api-design)
- [End-to-End Flows](#end-to-end-flows)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Security Considerations](#security-considerations)
- [Observability](#observability)
- [Deployment on Azure](#deployment-on-azure)
- [When to Choose Each Option](#when-to-choose-each-option)
- [Future Enhancements](#future-enhancements)

***

## Overview

This project provides a voice-enabled appointment scheduler that can:

- Register and authenticate users.
- Let users book, reschedule, or cancel appointments.
- Check provider availability.
- Store appointments in a relational database.
- Return responses as natural voice.
- Support both real-time direct audio and modular speech pipeline designs.

The assistant is intended for scenarios such as:

- Clinics and healthcare scheduling.
- Salons and service centers.
- Customer support intake.
- Internal enterprise booking workflows.

***

## Use Cases

A user should be able to say things like:

- "Book me with Dr. Rao tomorrow at 3 PM."
- "Move my appointment to Friday morning."
- "Cancel my appointment."
- "What slots are available this afternoon?"
- "Sign me in and check my upcoming bookings."

The backend validates identity, applies booking rules, prevents double-booking, and stores the final state in the database.

***

## Architecture Options

Two Azure-focused approaches are supported.

### Option 1: Direct Audio Model

This option uses a realtime multimodal model that accepts audio input directly and returns audio output in the same conversational session.

#### Best for

- Low-latency live voice assistants.
- More natural turn-taking.
- Phone-like and assistant-like interactions.
- Scenarios where voice experience matters more than transcript-first control.

#### High-level architecture

```mermaid
flowchart LR
    U[User]
    C[Web App / Mobile App / Voice Client]
    RT[Azure OpenAI Realtime]
    API[Backend API / Tool Orchestrator]
    AUTH[Authentication Service]
    DB[(Azure SQL Database)]
    KV[Azure Key Vault]

    U -->|Speech| C
    C -->|Realtime audio stream| RT
    RT -->|Tool call / function call| API
    API --> AUTH
    API --> DB
    API --> KV
    RT -->|Spoken response| C
    C --> U
```

#### Flow

1. The client captures user speech.
2. Audio is streamed to **Azure OpenAI Realtime**.
3. The model interprets intent and triggers backend tools.
4. The backend authenticates the user and validates authorization.
5. The backend queries appointment availability and updates the database.
6. The model returns a spoken response to the client.

#### Strengths

- Fewer steps in the voice loop.
- Lower perceived latency.
- More natural conversational experience.
- Good fit for real-time voice interactions.

#### Trade-offs

- Harder to inspect each stage than transcript-first systems.
- Requires tighter real-time session handling.
- Business rules must still remain in backend tools.

***

### Option 2: STT -> LLM -> TTS Pipeline

This option uses Azure AI Speech for recognition and synthesis, and Azure OpenAI for text reasoning.

#### Best for

- Clear orchestration and debugging.
- Easier transcript logging.
- Better step-by-step observability.
- Enterprise systems that want explicit control over each stage.

#### High-level architecture

```mermaid
flowchart LR
    U[User]
    STT[Azure AI Speech - Speech to Text]
    API[Backend API / Orchestrator]
    LLM[Azure OpenAI Chat Model]
    AUTH[Authentication Service]
    DB[(Azure SQL Database)]
    TTS[Azure AI Speech - Text to Speech]
    KV[Azure Key Vault]

    U -->|Speech| STT
    STT -->|Transcript| API
    API -->|Prompt + context| LLM
    LLM -->|Text response / tool intent| API
    API --> AUTH
    API --> DB
    API --> KV
    API -->|Final text response| TTS
    TTS -->|Voice response| U
```

#### Flow

1. User speech is transcribed with **Azure AI Speech**.
2. The backend sends the transcript and conversation context to **Azure OpenAI**.
3. The model determines the next action.
4. Backend APIs authenticate the user and apply scheduling rules.
5. Appointment records are read or updated in the database.
6. The final answer is synthesized back into speech.

#### Strengths

- Easier to monitor and test.
- Clear separation of speech, reasoning, and data layers.
- Better for auditing and prompt debugging.
- Simpler to plug into existing enterprise APIs.

#### Trade-offs

- Slightly higher latency than direct speech-to-speech.
- More moving parts in the request path.
- Turn-taking can feel less fluid if not optimized.

***

## Azure Services

Recommended Azure stack:

- **Azure OpenAI** for realtime or chat reasoning.
- **Azure AI Speech** for speech-to-text and text-to-speech in pipeline mode.
- **Azure App Service**, **Azure Functions**, or **Azure Container Apps** for the backend.
- **Azure SQL Database** for relational appointment storage.
- **Microsoft Entra ID** for identity and authentication.
- **Azure Key Vault** for secrets and credentials.
- **Application Insights** and **Azure Monitor** for observability.
- **Azure API Management** optionally for external API governance.

***

## Core Features

- Voice-based appointment booking.
- Rescheduling and cancellation.
- User sign-up and sign-in.
- Role-based access for customer, staff, and admin.
- Provider and slot availability lookup.
- Conversation history tracking.
- Tool-based backend execution for secure updates.
- Audit trails for appointment changes.

***

## Authentication

Authentication is required for protected operations such as creating, modifying, or canceling appointments.

### Recommended approach

- Use **Microsoft Entra ID** for identity.
- Validate JWT tokens in the backend.
- Use role-based authorization for sensitive actions.
- Keep authentication outside the model.
- Use managed identity where possible for service-to-service access.

### Auth flow

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant Entra as Microsoft Entra ID
    participant API as Backend API
    participant DB as Azure SQL

    User->>Client: Sign in
    Client->>Entra: Request token
    Entra-->>Client: Access token
    Client->>API: API call with bearer token
    API->>API: Validate token and roles
    API->>DB: Read/write scheduling data
    DB-->>API: Result
    API-->>Client: Authorized response
```

### Authorization examples

- **Customer**: View own appointments, create booking, reschedule own booking, cancel own booking.
- **Staff**: View schedules for assigned providers, assist booking.
- **Admin**: Manage providers, slots, and reporting.

***

## Database Design

A relational model works well for scheduling because the domain depends on strong consistency, conflict checks, and searchable records.

### Suggested tables

#### `users`

| Column | Type | Notes |
|---|---|---|
| id | UUID / uniqueidentifier | Primary key |
| auth_provider_id | string | Entra subject or external identity ID |
| full_name | string | User display name |
| email | string | Unique |
| phone_number | string | Optional |
| role | string | customer, staff, admin |
| created_at | datetime | Audit field |
| updated_at | datetime | Audit field |

#### `providers`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| name | string | Provider name |
| specialty | string | Optional |
| active | boolean | Status |
| created_at | datetime | Audit field |

#### `availability_slots`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| provider_id | UUID | FK to providers |
| slot_start | datetime | Slot start |
| slot_end | datetime | Slot end |
| status | string | available, reserved, blocked |
| created_at | datetime | Audit field |

#### `appointments`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | FK to users |
| provider_id | UUID | FK to providers |
| slot_id | UUID | FK to availability_slots |
| appointment_status | string | booked, cancelled, completed, rescheduled |
| booking_channel | string | voice, web, support |
| notes | text | Optional |
| created_at | datetime | Audit field |
| updated_at | datetime | Audit field |

#### `conversation_logs`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | FK to users |
| session_id | string | Voice/chat session identifier |
| input_text | text | Transcript or normalized utterance |
| model_response | text | Final assistant text |
| tool_called | string | Optional |
| created_at | datetime | Audit field |

#### `audit_events`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| actor_user_id | UUID | User or operator |
| event_type | string | create, update, cancel |
| entity_type | string | appointment, slot, provider |
| entity_id | UUID | Affected record |
| payload | json | Before/after or metadata |
| created_at | datetime | Audit field |

### Booking constraints

Recommended rules:

- A slot can only be booked once.
- Users can only manage their own appointments unless elevated role is present.
- Cancellation windows should be configurable.
- Slot times should be stored in UTC.
- Provider and slot lookups should be indexed.

***

## API Design

Example backend endpoints:

```http
POST   /api/auth/login
GET    /api/users/me
GET    /api/providers
GET    /api/providers/{providerId}/availability?date=2026-04-10
POST   /api/appointments
PATCH  /api/appointments/{appointmentId}/reschedule
PATCH  /api/appointments/{appointmentId}/cancel
GET    /api/appointments/me
POST   /api/voice/session
POST   /api/voice/tool/availability
POST   /api/voice/tool/book
POST   /api/voice/tool/cancel
```

### Example appointment payload

```json
{
  "userId": "user-123",
  "providerId": "provider-456",
  "slotId": "slot-789",
  "notes": "General consultation",
  "bookingChannel": "voice"
}
```

### Tool contract idea

When the model decides to take action, it should call backend tools instead of writing directly to the database.

Example tools:

- `authenticate_user`
- `get_user_profile`
- `check_provider_availability`
- `book_appointment`
- `reschedule_appointment`
- `cancel_appointment`
- `get_upcoming_appointments`

***

## End-to-End Flows

### Booking flow

```mermaid
sequenceDiagram
    participant U as User
    participant V as Voice Layer
    participant M as Model
    participant A as Backend API
    participant D as Database

    U->>V: "Book an appointment tomorrow at 3 PM"
    V->>M: Audio or transcript
    M->>A: authenticate_user()
    A-->>M: user verified
    M->>A: check_provider_availability(date, time)
    A->>D: Query slots
    D-->>A: Available slots
    A-->>M: Slot options
    M->>A: book_appointment(slot_id)
    A->>D: Insert appointment, reserve slot
    D-->>A: Booking success
    A-->>M: Confirmation details
    M-->>V: Spoken confirmation
    V-->>U: "Your appointment is booked"
```

### Reschedule flow

1. Authenticate user.
2. Fetch upcoming appointments.
3. Ask which appointment to move.
4. Check new slot availability.
5. Update the appointment and slot state atomically.
6. Return spoken confirmation.

### Cancellation flow

1. Authenticate user.
2. Verify ownership or privileged role.
3. Update appointment status to cancelled.
4. Release the slot.
5. Save an audit event.
6. Return spoken confirmation.

***

## Project Structure

```text
azure-voice-appointment-agent/
├── client/
│   ├── web/
│   └── mobile/
├── server/
│   ├── api/
│   ├── services/
│   ├── tools/
│   ├── auth/
│   ├── prompts/
│   └── middleware/
├── db/
│   ├── migrations/
│   ├── schema/
│   └── seeds/
├── infra/
│   ├── bicep/
│   ├── terraform/
│   └── pipelines/
├── docs/
│   ├── architecture/
│   └── api/
├── tests/
└── README.md
```

***

## Environment Variables

Example `.env` layout:

```bash
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_DEPLOYMENT=
AZURE_SPEECH_KEY=
AZURE_SPEECH_REGION=
AZURE_SQL_CONNECTION_STRING=
AZURE_KEY_VAULT_URI=
AZURE_CLIENT_ID=
AZURE_TENANT_ID=
AZURE_CLIENT_SECRET=
APPINSIGHTS_CONNECTION_STRING=
JWT_AUDIENCE=
JWT_ISSUER=
```

> For production, prefer managed identity and Key Vault references over storing long-lived secrets in app settings.

***

## Security Considerations

- Never let the model directly mutate the database.
- Validate every tool call on the backend.
- Use parameterized queries or an ORM.
- Enforce role checks server-side.
- Store secrets in **Azure Key Vault**.
- Use **Microsoft Entra ID** or another trusted identity provider for authentication.
- Log booking changes in an audit table.
- Mask sensitive PII in logs where required.
- Use HTTPS end to end.

***

## Observability

Recommended telemetry:

- Request latency.
- Speech recognition latency.
- LLM latency.
- TTS latency.
- Booking success/failure rate.
- Tool-call success/failure.
- Auth failure counts.
- Database conflict rates.
- Active voice sessions.

Recommended Azure services:

- **Application Insights** for app telemetry.
- **Azure Monitor** for metrics and alerts.
- **Log Analytics** for querying traces.

***

## Deployment on Azure

### Backend hosting options

- **Azure App Service** for fast PaaS deployment.
- **Azure Container Apps** for containerized microservices.
- **Azure Functions** for event-driven tool handlers.

### Typical production deployment

```mermaid
flowchart TB
    Client[Client App]
    APIM[Azure API Management]
    APP[Azure App Service / Container Apps]
    AOAI[Azure OpenAI]
    Speech[Azure AI Speech]
    SQL[(Azure SQL Database)]
    KV[Azure Key Vault]
    AI[Application Insights]
    Entra[Microsoft Entra ID]

    Client --> APIM
    APIM --> APP
    APP --> AOAI
    APP --> Speech
    APP --> SQL
    APP --> KV
    APP --> AI
    Client --> Entra
    APP --> Entra
```

### Deployment checklist

- Provision Azure OpenAI deployment.
- Provision Azure AI Speech resource.
- Provision Azure SQL Database.
- Configure Microsoft Entra app registration.
- Configure managed identity for backend services.
- Store secrets in Key Vault.
- Enable Application Insights.
- Apply database migrations.
- Configure CI/CD.

***

## When to Choose Each Option

### Choose Option 1: Direct Audio Model when

- You want the most natural voice interaction.
- Latency is a top requirement.
- You are building a real-time assistant or phone experience.
- You can handle realtime session complexity.

### Choose Option 2: STT -> LLM -> TTS when

- You need explicit transcripts.
- You want easier debugging and compliance review.
- You prefer modular architecture.
- Your system already has backend orchestration patterns.

### Practical recommendation

- Start with **Option 2** for enterprise MVPs.
- Move to **Option 1** when low-latency voice UX becomes a priority.

***

## Future Enhancements

- Multi-language support.
- Calendar integration with Outlook or Google Calendar.
- SMS/email reminders.
- No-show prediction.
- Waitlist handling.
- RAG for organization policy FAQs.
- Voice biometrics or stronger verification for high-risk operations.
- Call center SIP integration.

***
