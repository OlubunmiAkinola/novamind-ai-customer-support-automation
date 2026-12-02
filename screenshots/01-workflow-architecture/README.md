# NovaMind Academy — Workflow Architecture

## n8n Workflow Implementation and Visual Evidence

This directory contains the reviewed and sanitized
workflow architecture screenshots supporting the
NovaMind Academy AI-Powered Multi-Channel Customer
Support and Human Escalation System.

## Workflow Evidence Register

| Evidence ID | Workflow | Publication Status |
|---|---|---|
| WF-01 | Email Intake | Published |
| WF-02 | WhatsApp Intake | Published |
| WF-03 | Central Customer Identification and CRM | Published |
| WF-04 | AI Understanding Engine | Pending upload |
| WF-05 | Escalation Handler | Pending upload |
| WF-06 | Response Delivery Router | Pending upload |
| WF-07 | Human Support Dashboard API | Pending upload |

---

## 01. Email Intake Workflow

**Evidence ID:** WF-01

**Workflow:** NovaMind: Channel 02 - Email

**Platform:** n8n

**Validation Reference:** VAL-02

### Workflow Responsibilities

- Receive incoming customer emails through Gmail.
- Extract and normalize applicable email fields.
- Generate message identifiers.
- Prepare structured message envelopes.
- Submit customer information for centralized processing.

### Implementation Components

1. Receive Customer Email.
2. Extract and Normalise Email Fields.
3. Generate Message ID and Build Envelope.
4. Central Customer ID Workflow.
5. Send to Central AI (Phase 3).

### Visual Evidence

![NovaMind Academy Email Intake Workflow](./01-email-intake-workflow.png)

*Figure 1 — NovaMind Academy Email Intake workflow illustrating Gmail message reception, email field normalization, message identifier generation, structured message preparation, and integration with centralized customer processing.*

**Evidence Status:** Reviewed, sanitized, and published.

[View full-resolution workflow screenshot](./01-email-intake-workflow.png)

### Security and Privacy

Private infrastructure information has been obscured
in the reviewed screenshot.

### Evidence Interpretation

The workflow canvas demonstrates implementation
structure and integration design. Successful runtime
execution is documented separately.

---

## 02. WhatsApp Intake Workflow

**Evidence ID:** WF-02

**Workflow:** Channel 03 - WhatsApp (Live)

**Platform:** n8n

**Validation Reference:** VAL-03

### Workflow Responsibilities

- Receive incoming WhatsApp messages through a webhook.
- Validate incoming customer messages.
- Prevent messages that fail the applicable validation conditions from proceeding through the main processing route.
- Extract and normalize applicable WhatsApp message fields.
- Generate unique message identifiers.
- Prepare structured message envelopes.
- Submit normalized customer information for centralized processing.
- Support customer identification and cross-channel conversation continuity.

### Implementation Components

1. Receive WhatsApp Message.
2. Is Valid Incoming Customer Message?
3. Normalize WhatsApp Data.
4. Generate Message ID and Build Envelope.
5. Central Customer ID Workflow.

### Workflow Processing Logic

```mermaid
flowchart LR
    A[Receive WhatsApp Message] --> B{Valid Incoming Customer Message?}
    B -->|True| C[Normalize WhatsApp Data]
    B -->|False| D[End Processing]
    C --> E[Generate Message ID and Build Envelope]
    E --> F[Central Customer ID Workflow]
```

The diagram represents the principal logical processing route visible in the implemented workflow.

### Visual Evidence

![NovaMind Academy WhatsApp Intake Workflow](./02-whatsapp-intake-workflow.png)

*Figure 2 — NovaMind Academy WhatsApp Intake workflow illustrating webhook-based message reception, conditional message validation, data normalization, message identifier generation, structured message preparation, and integration with centralized customer processing.*

**Evidence Status:** Reviewed, sanitized, and published.

[View full-resolution workflow screenshot](./02-whatsapp-intake-workflow.png)

### Technical Significance

The WhatsApp Intake workflow demonstrates the application of:

- Webhook-based communication integration.
- Conditional workflow routing.
- Incoming message validation.
- Data normalization.
- Structured message preparation.
- Message-level identification.
- Modular workflow integration.
- Centralized customer support architecture.

The workflow separates channel-specific message reception from centralized customer identification and subsequent AI-assisted processing.

This separation supports maintainability and consistent customer processing across supported communication channels.

### Security and Privacy

Private infrastructure information has been obscured in the reviewed screenshot.

The public visual evidence does not intentionally expose webhook addresses, authentication credentials, customer telephone numbers, or sensitive execution payloads.

### Evidence Interpretation

The workflow canvas demonstrates implementation structure, conditional routing, and integration design.

Successful runtime execution and live WhatsApp communication are documented separately through applicable controlled testing evidence.

The screenshot does not independently establish guaranteed message delivery or production-scale reliability.

---
---

## 03. Central Customer Identification and CRM Workflow

**Evidence ID:** WF-03

**Workflow:** NovaMind: Central Customer Identification and CRM

**Platform:** n8n

**Integrated Systems:** Google Sheets CRM, AI Understanding Engine, Response Delivery Router

**Architecture Role:** Centralized Customer Processing and Workflow Orchestration

### Workflow Overview

The Central Customer Identification and CRM workflow serves as a core orchestration layer within the NovaMind Academy AI-Powered Multi-Channel Customer Support and Human Escalation System.

It receives normalized customer messages from connected communication channels and coordinates customer identification, customer record management, conversation logging, AI processing, and conditional response delivery.

Rather than maintaining separate customer processing systems for each communication channel, the architecture consolidates applicable customer information and interactions into a centralized processing workflow.

This approach supports consistent customer identification, structured CRM operations, and cross-channel customer experience management.

### Workflow Responsibilities

- Receive normalized customer messages from connected communication channels.
- Extract customer identification and lookup fields.
- Search existing customer records using email addresses.
- Perform secondary customer identification using phone numbers where applicable.
- Update existing customer records when a matching record is identified.
- Generate new customer identifiers when no applicable match is found.
- Create new customer records within the centralized CRM.
- Consolidate customer information into a structured customer context.
- Log incoming customer conversations within the CRM.
- Submit customer context and conversation information to the AI Understanding Engine.
- Prepare structured response delivery packages.
- Evaluate whether an AI-generated response should be delivered.
- Route eligible responses to the Response Delivery Router.
- Return customer processing information to the originating channel.
- Support cross-channel customer identification and conversation continuity.

### Implementation Components

| No. | Workflow Component | Primary Responsibility |
|---|---|---|
| 1 | Receive Normalized Message | Receive structured incoming customer messages |
| 2 | Extract Lookup Fields | Prepare customer identification fields |
| 3 | Search Customer By Email | Search existing CRM records using email |
| 4 | Email Match Found? | Evaluate email-based customer identification |
| 5 | Update Existing Customer Record | Update an identified customer record |
| 6 | Search Customer By Phone | Perform secondary customer lookup |
| 7 | Phone Match Found? | Evaluate phone-based customer identification |
| 8 | Update Existing Customer - Phone Match | Update a customer identified through phone matching |
| 9 | Generate New Customer ID | Generate an identifier for a new customer |
| 10 | Create New Customer Record | Create a customer record within the CRM |
| 11 | Build Customer Context | Consolidate applicable customer information |
| 12 | Log Conversation to CRM | Record the incoming customer interaction |
| 13 | AI Understanding Engine | Submit information for AI-assisted processing |
| 14 | Prepare Response Delivery Package | Structure information required for response delivery |
| 15 | Should Deliver AI Response? | Evaluate response delivery eligibility |
| 16 | Send to Response Delivery Router | Forward eligible responses for channel-specific delivery |
| 17 | Return Customer Profile to Channel | Return processing information to the originating channel |

### Workflow Processing Logic

```mermaid
flowchart TD
    A[Receive Normalized Message] --> B[Extract Lookup Fields]
    B --> C[Search Customer By Email]
    C --> D{Email Match Found?}

    D -->|Yes| E[Update Existing Customer Record]
    D -->|No| F[Search Customer By Phone]

    F --> G{Phone Match Found?}

    G -->|Yes| H[Update Existing Customer - Phone Match]
    G -->|No| I[Generate New Customer ID]

    I --> J[Create New Customer Record]

    E --> K[Build Customer Context]
    H --> K
    J --> K

    K --> L[Log Conversation to CRM]
    L --> M[AI Understanding Engine]
    M --> N[Prepare Response Delivery Package]
    N --> O{Should Deliver AI Response?}

    O -->|Yes| P[Send to Response Delivery Router]
    O -->|No| Q[Return Customer Profile to Channel]

    P --> Q
```

The diagram represents the principal logical processing routes visible within the implemented workflow.

### Customer Identification Strategy

The workflow implements a sequential customer identification strategy.

```mermaid
flowchart TD
    A[Incoming Customer Information] --> B{Email Match Found?}

    B -->|Yes| C[Update Existing Customer]
    B -->|No| D{Phone Match Found?}

    D -->|Yes| E[Update Existing Customer]
    D -->|No| F[Generate Customer ID]

    F --> G[Create Customer Record]

    C --> H[Unified Customer Context]
    E --> H
    G --> H
```

The identification strategy prioritizes email-based matching, followed by phone-based matching where applicable.

When neither lookup produces an applicable match, the workflow follows the new customer creation route.

This design supports customer record consistency and reduces unnecessary duplicate record creation under the implemented matching conditions.

It does not independently guarantee complete identity resolution or duplicate prevention across all possible customer data scenarios.

### Visual Evidence

Due to the width and complexity of the implemented workflow, the visual evidence is presented using one complete architecture screenshot and two detailed component screenshots.

#### Figure 3A — Complete Workflow Architecture

![Central Customer Identification and CRM Workflow](./03-central-customer-identification-crm.png)

*Figure 3A — Complete NovaMind Academy Central Customer Identification and CRM workflow illustrating customer lookup, conditional record management, customer context preparation, conversation logging, AI integration, and conditional response delivery.*

**Evidence Status:** Reviewed, sanitized, and published.

[View full-resolution workflow screenshot](./03-central-customer-identification-crm.png)

#### Figure 3B — Customer Identification and Matching

![Customer Identification and Matching](./03a-customer-identification-and-matching.png)

*Figure 3B — Detailed customer identification and CRM record management components illustrating email-based matching, phone-based matching, existing customer updates, new customer identifier generation, and customer record creation.*

**Evidence Status:** Reviewed and published.

[View full-resolution customer identification screenshot](./03a-customer-identification-and-matching.png)

#### Figure 3C — CRM, AI and Response Routing

![CRM AI and Response Routing](./03b-crm-ai-and-response-routing.png)

*Figure 3C — Detailed centralized processing components illustrating customer context preparation, conversation logging, AI Understanding Engine integration, response delivery package preparation, conditional response routing, and return of customer processing information.*

**Evidence Status:** Reviewed, sanitized, and published.

[View full-resolution CRM and AI integration screenshot](./03b-crm-ai-and-response-routing.png)

### Technical Significance

The Central Customer Identification and CRM workflow demonstrates the application of:

- Webhook-based workflow integration.
- Centralized workflow orchestration.
- Conditional workflow branching.
- Sequential customer identification.
- Email-based customer matching.
- Phone-based customer matching.
- Customer identifier generation.
- Existing customer record management.
- Automated customer record creation.
- Structured customer context preparation.
- Google Sheets CRM integration.
- Automated conversation logging.
- AI workflow integration.
- Conditional response delivery.
- Modular workflow architecture.
- Cross-channel customer processing.

### Integration Architecture

```mermaid
flowchart TD
    A[Website Chat] --> D[Central Customer Identification and CRM]
    B[Email Intake] --> D
    C[WhatsApp Intake] --> D

    D --> E[(Google Sheets CRM)]
    D --> F[AI Understanding Engine]

    F --> G[Escalation Handler]
    G --> H[Human Support Operations]

    F --> D
    D --> I[Response Delivery Router]

    I --> J[Applicable Communication Channel]
```

The integration diagram provides a simplified architectural representation of the centralized workflow and its relationships with other system components.

The AI Understanding Engine and Escalation Handler operate as separate workflow components.

Human escalation processing is coordinated through the applicable AI and escalation workflows rather than being performed directly by the Central Customer Identification and CRM workflow.

### Business and Operational Significance

The centralized processing architecture is designed to address common operational challenges associated with fragmented customer communication systems.

| Operational Challenge | Implemented Design Approach |
|---|---|
| Customer information distributed across communication channels | Centralized customer processing |
| Repeated customer identification | Sequential email and phone matching |
| Inconsistent customer records | Conditional customer record updates and creation |
| Manual customer data entry | Automated CRM record management |
| Disconnected customer interactions | Centralized conversation logging |
| Limited customer context during support interactions | Structured customer context preparation |
| Fragmented AI processing | Integration with a dedicated AI Understanding Engine |
| Uncontrolled automated responses | Conditional response delivery evaluation |
| Complex multi-channel response management | Integration with a dedicated Response Delivery Router |

The architecture is intended to support operational consistency, reduce repetitive administrative activities, and improve the availability of customer information during support processing.

These represent intended operational benefits rather than independently measured production outcomes.

### Security and Privacy

The published screenshots have undergone visual review before inclusion within the public repository.

Private infrastructure information visible within the HTTP Request node subtitles has been obscured where applicable.

The screenshots are intended to demonstrate workflow architecture without intentionally exposing:

- Private webhook URLs.
- API credentials.
- Authentication tokens.
- Customer contact information.
- Customer conversation records.
- Private CRM data.
- Internal infrastructure configuration.

The visual review applies to the published screenshots and does not constitute a comprehensive infrastructure security assessment.

### Evidence Interpretation

The three screenshots provide complementary visual evidence of the implemented workflow architecture.

The complete workflow screenshot demonstrates the overall processing structure, while the detailed screenshots provide improved visibility into the customer identification and centralized processing components.

The workflow canvas demonstrates implementation structure and integration design.

Successful runtime execution, functional behavior, and end-to-end validation are documented separately within the project testing and validation documentation.

The screenshots do not independently establish production reliability, scalability, complete identity resolution, or measured operational performance.

### Supporting Documentation

- [System Architecture](../../documentation/system-architecture.md)
- [Workflow Guide](../../documentation/workflow-guide.md)
- [CRM Data Model](../../documentation/crm-data-model.md)
- [Escalation Lifecycle](../../documentation/escalation-lifecycle.md)
- [Testing and Validation](../../documentation/testing-and-validation.md)
- [Workflow Exports](../../workflows/)

---

## Related Documentation

- [System Architecture](../../documentation/system-architecture.md)
- [Workflow Guide](../../documentation/workflow-guide.md)
- [Testing and Validation](../../documentation/testing-and-validation.md)
- [Workflow Exports](../../workflows/)

---

[Return to Screenshots and Visual Evidence](../README.md)

[Return to Project README](../../README.md)
