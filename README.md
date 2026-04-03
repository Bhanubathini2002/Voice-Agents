# Voice-Agents


# Azure Voice Agent for Appointment Scheduling

An Azure-first voice agent for appointment scheduling with secure user authentication, database-backed persistence, and two supported voice architectures:

1. **Direct speech-to-speech** using Azure OpenAI Realtime.
2. **Speech-to-text -> LLM -> text-to-speech** using Azure AI Speech and Azure OpenAI.

This repository is designed for production-oriented implementations where authentication, business rules, scheduling integrity, and observability stay in the backend.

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



## Forecasting for Voice Agent Operations

This project can also be extended with **time-series forecasting** to improve operational readiness for voice-based scheduling systems.

### Why forecasting matters in voice agents

Voice agents do more than answer requests in real time.  
They also generate operational signals that help teams prepare for future demand.

With historical voice traffic data, the platform can forecast:

- Call volume by hour, day, and week.
- Peak traffic windows for staffing readiness.
- Appointment booking surges by campaign, clinic, or provider.
- Retry / transfer spikes that may signal system friction.
- Infrastructure demand for speech, LLM, and telephony workloads.

### Example business value

- Predict busy hours and route overflow traffic before queues increase.
- Schedule human support coverage more accurately.
- Pre-scale backend services for expected spikes.
- Detect abnormal traffic patterns early.
- Improve SLA adherence for real-time scheduling workflows.

### Proposed forecasting architecture

```mermaid
flowchart TD
    A[Voice Calls / Sessions] --> B[Speech Pipeline or Realtime Audio]
    B --> C[Conversation Logs + Booking Events]
    C --> D[Time-Series Feature Store]
    D --> E[Forecasting Models]
    E --> F[Predicted Call Volume / Traffic Load]
    F --> G[Staffing Planner]
    F --> H[Autoscaling Rules]
    F --> I[Queue / Overflow Routing]
    F --> J[Ops Dashboard]
```

### Forecasting use cases

| Forecast Type | Input Data | Output | Operational Action |
|---|---|---|---|
| Call-volume forecast | Historical sessions, timestamps, weekday/hour patterns | Expected call count | Staff planning |
| Booking-demand forecast | Appointment requests by provider/location | Expected booking load | Slot management |
| Transfer-rate forecast | Escalation history, failed intents, retries | Transfer probability | Add human support |
| Latency-demand forecast | Concurrent sessions, speech + LLM timings | Infra pressure estimate | Pre-scale services |

### Suggested data signals

Useful signals for forecasting include:

- call timestamp,
- session duration,
- channel,
- booking vs cancellation intent,
- provider or department,
- transfer count,
- failed auth attempts,
- speech latency,
- LLM latency,
- tool-call failures,
- holiday and campaign indicators.

### Operational impact

By adding forecasting, the voice agent becomes not just a conversational interface, but also an **AI-assisted operations system** for workforce planning, traffic preparedness, and service reliability.


