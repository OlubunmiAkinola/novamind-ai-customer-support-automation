
# NovaMind Academy — System Architecture

## 1. Introduction

NovaMind Academy is an AI-powered multi-channel customer support and human escalation system designed for an online learning platform.

The system integrates customer communication channels, centralized customer relationship management, AI-powered customer understanding, knowledge-based responses, automated escalation, and human support operations into a unified architecture.

The project was developed as part of the BigBrain n8n Internship Program to demonstrate the practical application of AI, workflow automation, CRM integration, and customer support operations.

## 2. Architecture Objectives

The architecture was designed to:

- Centralize customer interactions across multiple communication channels.
- Maintain consistent customer identification and conversation history.
- Reduce repetitive manual customer support tasks.
- Generate context-aware and knowledge-grounded responses.
- Identify customer issues requiring human intervention.
- Prevent unnecessary duplicate escalations.
- Provide human agents with relevant customer context.
- Maintain visibility into customer interactions and escalation outcomes.
- Support modular workflow maintenance and future expansion.

## 3. High-Level System Architecture

```mermaid
flowchart TD
    subgraph Channels["Customer Communication Channels"]
        WEB["Website Live Chat"]
        WA["WhatsApp"]
        EMAIL["Email"]
    end

    subgraph Intake["Channel Intake Layer"]
        WAI["WhatsApp Intake"]
        EMI["Email Intake"]
    end

    subgraph Core["Central Automation Layer - n8n"]
        CRM["Customer Identification and CRM"]
        AI["AI Understanding Engine"]
        ESC["Escalation Handler"]
        ROUTER["Response Delivery Router"]
        API["Human Support Dashboard API"]
    end

    subgraph Data["Centralized Data Layer"]
        CUSTOMERS["Customers"]
        CONVERSATIONS["Conversations"]
        ESCALATIONS["Escalations"]
        KB["Knowledge Base"]
    end

    subgraph Services["External Services"]
        OPENAI["OpenAI"]
        GMAIL["Gmail"]
        WSAPI["WhatsApp API"]
    end

    subgraph Human["Human Support Layer"]
        DASH["Lovable Support Dashboard"]
        AGENT["Human Support Agent"]
    end

    WEB --> CRM
    WA --> WAI
    EMAIL --> EMI
    WAI --> CRM
    EMI --> CRM

    CRM <--> CUSTOMERS
    CRM --> CONVERSATIONS
    CRM --> AI

    AI <--> OPENAI
    AI --> KB
    AI <--> CONVERSATIONS
    AI --> ESCALATIONS
    AI -->|Understanding result| CRM
    AI -->|Human intervention required| ESC

    CRM -->|Eligible response| ROUTER
    ESC <--> ESCALATIONS
    ESC --> CUSTOMERS
    ESC --> CONVERSATIONS
    ESC --> GMAIL

    ROUTER --> GMAIL
    ROUTER --> WSAPI
    ROUTER --> CONVERSATIONS
    ROUTER -->|Chat response package| CRM
    CRM -->|Webhook response| WEB

    AGENT <--> DASH
    DASH <--> API
    API <--> ESCALATIONS
    API <--> CUSTOMERS
```

The architecture separates customer communication, workflow orchestration, AI decision-making, data management, response delivery, and human support responsibilities.

## 4. Technology Stack

| Technology | Architectural Responsibility |
|---|---|
| n8n | Workflow orchestration, integration, routing, and business logic |
| OpenAI | Customer message understanding, classification, and response generation |
| Google Sheets | Centralized CRM, conversation history, knowledge base, and escalation records |
| Lovable | Customer-facing website, live chat interface, and human support dashboard |
| Gmail | Customer email communication and internal escalation notifications |
| WhatsApp API | WhatsApp message delivery and channel integration |
| Webhooks | Communication between frontend interfaces and backend workflows |
| JavaScript | Data normalization, validation, transformation, and custom business logic |
| JSON | Structured data exchange between workflows |

## 5. Architectural Layers

### 5.1 Customer Communication Layer

Customers interact with NovaMind Academy through three supported channels:

- Website Live Chat
- WhatsApp
- Email

Each channel provides an entry point into the centralized customer support system.

The website chat connects directly to the central customer identification workflow, while WhatsApp and email use dedicated intake workflows.

### 5.2 Channel Intake and Normalization Layer

The intake layer converts incoming channel-specific messages into a standardized structure.

Its responsibilities include:

- Receiving incoming customer messages.
- Validating incoming message eligibility.
- Extracting customer identification information.
- Normalizing message content.
- Generating unique message identifiers.
- Capturing channel and timestamp information.
- Forwarding normalized messages to the central workflow.

This allows downstream workflows to process messages consistently regardless of their original communication channel.

### 5.3 Central Customer Identification and CRM Layer

This layer acts as the central coordination point for incoming customer interactions.

Its responsibilities include:

- Searching existing customer records using available email or phone information.
- Creating new customer records when no matching customer is identified.
- Updating existing customer profiles.
- Maintaining unique customer identifiers.
- Recording incoming customer conversations.
- Building structured customer context.
- Forwarding customer context to the AI Understanding Engine.
- Coordinating eligible response delivery.

Cross-channel customer recognition depends on the availability and consistency of customer identifiers.

### 5.4 AI Understanding Layer

The AI Understanding Engine transforms customer messages into structured support decisions.

The engine combines:

- Current customer message.
- Customer profile information.
- Relevant conversation history.
- Existing escalation context.
- Knowledge base information.
- Academy course and support policies.
- AI classification and response instructions.

The AI engine evaluates customer intent, urgency, sentiment, and the need for human intervention.

Structured AI responses are parsed and validated before downstream processing.

### 5.5 Human Escalation Layer

The escalation layer manages customer issues that require human intervention.

Its responsibilities include:

- Receiving structured escalation requests.
- Retrieving relevant customer and conversation information.
- Checking for existing escalation records.
- Creating or updating escalation cases.
- Generating escalation summaries.
- Sending internal support notifications.
- Updating relevant CRM records.

The system supports immediate, conditional, and retry-based escalation categories.

### 5.6 Response Delivery Layer

The Response Delivery Router coordinates the delivery of eligible customer responses.

Its responsibilities include:

- Validating response packages.
- Checking delivery eligibility.
- Applying channel-specific formatting.
- Routing responses to the appropriate communication channel.
- Recording delivery outcomes.
- Handling supported delivery failure conditions.

The delivery layer helps separate customer response generation from channel-specific communication logic.

### 5.7 Human Support Management Layer

The Lovable human support dashboard provides an interface for managing escalated customer issues.

The dashboard communicates with the n8n Human Support Dashboard API.

Supported operations include:

- Listing escalation cases.
- Retrieving individual escalation details.
- Assigning or reassigning support agents.
- Updating escalation status.
- Resolving cases with resolution notes.
- Reopening resolved cases with documented reasons.

The dashboard API synchronizes supported case management actions with the centralized CRM.

## 6. Workflow Architecture

The backend consists of seven modular n8n workflows.

| Workflow | Primary Responsibility |
|---|---|
| [01 — Email Intake](../workflows/01-email-intake.json) | Receives and normalizes customer email messages |
| [02 — WhatsApp Intake](../workflows/02-whatsapp-intake.json) | Receives and validates incoming WhatsApp messages |
| [03 — Central Customer Identification and CRM](../workflows/03-central-customer-identification-crm.json) | Identifies customers, records conversations, and coordinates AI processing |
| [04 — AI Understanding Engine](../workflows/04-ai-understanding-engine.json) | Understands customer messages, generates responses, and determines escalation requirements |
| [05 — Escalation Handler](../workflows/05-escalation-handler.json) | Creates or updates escalation records and sends internal notifications |
| [06 — Response Delivery Router](../workflows/06-response-delivery-router.json) | Routes eligible customer responses and records delivery outcomes |
| [07 — Human Support Dashboard API](../workflows/07-human-support-dashboard-api.json) | Supports human-led escalation case management |

Each workflow has a defined operational responsibility, reducing the need to maintain all system logic within a single automation.

## 7. End-to-End Customer Message Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant CH as Communication Channel
    participant CRM as Central CRM Workflow
    participant DB as Google Sheets
    participant AI as AI Understanding Engine
    participant LLM as OpenAI
    participant E as Escalation Handler
    participant R as Response Delivery Router
    participant H as Human Support

    C->>CH: Submit customer inquiry
    CH->>CRM: Forward normalized message
    CRM->>DB: Identify or create customer
    CRM->>DB: Record conversation
    CRM->>AI: Send customer context
    AI->>DB: Retrieve history and knowledge
    AI->>LLM: Submit understanding request
    LLM-->>AI: Structured AI result
    AI->>AI: Parse and validate result
    AI->>DB: Update conversation

    alt Eligible automated response
        AI-->>CRM: Return understanding result
        CRM->>R: Forward response package
        R-->>CH: Deliver or return response
        CH-->>C: Customer response
    else Human intervention required
        AI->>E: Trigger escalation
        E->>DB: Create or update case
        E->>H: Send support notification
        E-->>AI: Return escalation outcome
        AI-->>CRM: Return understanding result
        CRM-->>CH: Return channel-appropriate outcome
        H->>DB: Manage case through dashboard API
    end
```

This diagram represents the logical interaction flow. Channel-specific acknowledgments and delivery behavior may differ depending on the workflow route.

## 8. Centralized Data Architecture

Google Sheets serves as the centralized data layer for the functional prototype.

The primary data components are:

| Data Component | Purpose |
|---|---|
| Customers | Customer identity, contact information, and support context |
| Conversations | Incoming messages, AI understanding, responses, and delivery information |
| Escalations | Human support cases, assignment, status, and resolution information |
| Knowledge Base | Reference information used to support customer responses |

```mermaid
flowchart LR
    CUSTOMER["Customers"]
    CONVERSATION["Conversations"]
    ESCALATION["Escalations"]
    KNOWLEDGE["Knowledge Base"]
    AI["AI Understanding Engine"]

    CUSTOMER -->|Customer ID| CONVERSATION
    CUSTOMER -->|Customer ID| ESCALATION
    CONVERSATION -->|Message and case context| ESCALATION
    CONVERSATION -->|Conversation history| AI
    KNOWLEDGE -->|Reference information| AI
    AI -->|Understanding results| CONVERSATION
```

Customer identifiers and message identifiers support logical relationships between records.

Google Sheets does not enforce relational database constraints. Record integrity therefore depends on workflow validation, matching logic, and consistent field management.

## 9. Cross-Channel Customer Continuity

A key architectural capability is the ability to maintain customer context across supported communication channels.

For example:

1. A customer submits a course inquiry through website live chat.
2. The system creates or identifies the customer record.
3. The conversation is recorded in the centralized CRM.
4. The customer later communicates through another supported channel.
5. The system attempts to identify the customer using available matching information.
6. Relevant previous conversations are retrieved.
7. The AI engine uses available context to generate an appropriate response.

This approach reduces fragmented customer interactions and supports more consistent customer service.

Cross-channel continuity requires matching identifiers or previously established customer identity information. It does not imply automatic recognition of every customer across unrelated contact details.

## 10. AI Decision-Making Architecture

The AI Understanding Engine uses a structured decision process rather than relying solely on unrestricted text generation.

```mermaid
flowchart TD
    A["Customer Context"] --> B["Retrieve Conversation History"]
    B --> C["Check Existing Escalation Context"]
    C --> D{"Existing escalation blocks automated handling?"}

    D -->|Yes| E["Return Controlled Escalation Outcome"]
    D -->|No| F["Retrieve Knowledge Base"]

    F --> G["Build AI Context"]
    G --> H["Generate Structured AI Understanding"]
    H --> I["Parse and Validate Output"]
    I --> J{"Valid AI output?"}

    J -->|No| K["Human Review Fallback"]
    J -->|Yes| L{"Human intervention required?"}

    L -->|Yes| M["Trigger Escalation Handler"]
    L -->|No| N["Return Eligible AI Response"]
```

The decision-making process considers:

- Customer intent.
- Message urgency.
- Customer sentiment.
- Conversation context.
- Available knowledge.
- Existing escalation status.
- Human intervention requirements.

AI-generated decisions remain subject to workflow validation and predefined business rules.

The human-review fallback is designed for supported invalid-output conditions. Infrastructure and API failure handling require additional production hardening.

## 11. Human-in-the-Loop Architecture

Human support remains an essential component of the system.

Issues requiring additional investigation, sensitive handling, or human decision-making can be routed to the escalation workflow.

The human support dashboard provides operational visibility and case management capabilities.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress: Agent begins handling
    Open --> Resolved: Case resolved
    InProgress --> Resolved: Resolution recorded
    Resolved --> Open: Reopened with reason
```

Agent assignment and reassignment are separate case management actions that can occur during the escalation lifecycle.

The dashboard supports recording resolution notes and reopening reasons, helping maintain continuity when a customer issue requires further attention.

This architecture allows automation to support human agents rather than replace human judgment in every situation.

## 12. Security and Privacy Architecture

The public repository contains sanitized workflow exports intended for portfolio demonstration and technical review.

Environment-specific configuration has been replaced or removed, including:

- Private credential references.
- API authentication secrets.
- Private spreadsheet identifiers.
- Personal notification email addresses.
- Private server configuration.
- Environment-specific webhook information.

The Human Support Dashboard API includes a header authentication requirement.

Users importing the workflows must configure their own credentials, endpoints, spreadsheet resources, and communication services.

Recommended production safeguards include:

- Authenticated internal webhooks.
- Secure credential storage.
- Server-side secret management.
- Role-based access control.
- Action-specific request validation.
- Customer data minimization.
- Audit logging.
- Rate limiting.
- Data retention policies.
- Credential rotation procedures.

Sanitized workflow exports should not be treated as independently security-certified deployment packages.

## 13. Reliability and Operational Considerations

The prototype includes workflow-level mechanisms for:

- Incoming message validation.
- Customer record matching.
- Structured AI response validation.
- Existing escalation detection.
- Response eligibility checks.
- CRM status updates.
- Supported delivery failure handling.
- Human support case management.

Additional reliability improvements would be required for production deployment, including:

- Persistent message queues.
- Comprehensive retry and timeout policies.
- Stronger idempotency guarantees.
- Concurrent update protection.
- Centralized monitoring and alerting.
- Automated integration testing.
- Backup and disaster recovery procedures.
- Comprehensive external API failure handling.

## 14. Architectural Design Decisions and Trade-offs

| Design Decision | Rationale | Trade-off |
|---|---|---|
| Modular n8n workflows | Separates operational responsibilities and simplifies maintenance | Requires coordination between workflows |
| Centralized CRM | Provides a unified source of customer support context | Depends on consistent record management |
| Google Sheets data layer | Accessible, transparent, and suitable for prototyping | Limited transactional integrity and scalability |
| Structured AI output | Supports predictable downstream processing | Requires careful prompt design and validation |
| Knowledge-grounded responses | Improves alignment with available business information | Depends on knowledge base quality and freshness |
| Human escalation | Supports issues requiring human judgment | Requires human agent availability |
| Dedicated delivery router | Separates response generation from channel delivery | Adds another integration layer |
| Lovable frontend | Provides accessible customer and agent interfaces | Requires additional production authentication and authorization safeguards |

## 15. Testing and Validation Scope

The original implementation was evaluated through controlled functional testing.

Test scenarios included:

- Incoming customer email processing.
- WhatsApp message processing.
- Website live chat interactions.
- Customer identification and CRM updates.
- Knowledge-based AI responses.
- Human escalation classification.
- Internal escalation notifications.
- Agent assignment.
- Escalation status updates.
- Case resolution.
- Case reopening.
- Dashboard and CRM synchronization.

These tests demonstrate functional prototype capabilities.

The sanitized public workflow exports require environment-specific configuration and have not been independently executed as a complete deployment package.

No production-scale performance, uptime, cost savings, or customer satisfaction improvements are claimed.

## 16. Future Architecture Enhancements

Potential future enhancements include:

- Migration to a relational database such as PostgreSQL.
- Improved customer identity resolution.
- Dedicated knowledge retrieval infrastructure.
- Role-based dashboard access.
- Secure server-side authentication.
- Centralized application monitoring.
- Automated regression testing.
- Improved message delivery retry mechanisms.
- Operational analytics and reporting.
- Additional customer communication channels.
- Scalable multi-agent support operations.

## 17. Conclusion

The NovaMind Academy architecture demonstrates how AI, workflow automation, centralized CRM, multi-channel communication, and human support operations can be integrated into a unified customer service system.

The modular architecture provides a foundation for maintaining customer context, automating routine support activities, and coordinating human intervention when necessary.

The project demonstrates practical capabilities in:

- AI workflow automation.
- System architecture and integration.
- CRM design and management.
- Customer support operations.
- Human-in-the-loop automation.
- Business process design.
- Technical documentation.

The current implementation is a functional prototype developed for demonstration and portfolio purposes.

---

## Project Information

**Project:** NovaMind Academy

**Developer:** Olubunmi Akinola

**Professional Focus:** Operations, CRM & AI Workflow Automation | Customer Success & Support Systems

**Program:** BigBrain n8n Internship Program

[Return to Project README](../README.md)
