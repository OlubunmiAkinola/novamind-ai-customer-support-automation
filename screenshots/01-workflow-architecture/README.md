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
## 04 — AI Understanding Engine

### Workflow Information

| Attribute | Details |
|---|---|
| Workflow ID | WF-04 |
| Workflow Name | NovaMind: Central - AI Understanding Engine |
| Workflow Category | AI Processing and Decision Intelligence |
| Automation Platform | n8n |
| AI Integration | OpenAI |
| CRM Integration | Google Sheets |
| Trigger Type | HTTP Webhook |
| Architecture | Centralized and Modular |
| Processing Model | Context-Aware AI-Assisted Customer Support |
| Human-in-the-Loop Integration | Conditional Escalation |
| Visual Evidence Status | Reviewed and Published |
| Implementation Status | Functional Prototype |

### Workflow Overview

The AI Understanding Engine serves as the centralized
intelligence and decision-processing component of the
NovaMind Academy customer support automation system.

The workflow receives structured customer context from
the Central Customer Identification and CRM workflow
and processes incoming customer communications using
available conversation history, escalation information,
organizational knowledge, and AI-assisted understanding.

Rather than treating every incoming customer message
as an isolated inquiry, the workflow incorporates
available historical context and existing escalation
information into its processing logic.

This architecture supports more informed customer
interactions while maintaining a separation between
automated assistance and cases requiring human
intervention.

The workflow integrates OpenAI for message understanding,
Google Sheets for CRM and knowledge retrieval, and
conditional workflow routing for escalation management.

Its responsibilities include:

- Receiving structured customer context.
- Retrieving recent conversation history.
- Checking existing escalation information.
- Evaluating current message relevance.
- Applying escalation-aware processing logic.
- Preparing historical conversation context.
- Retrieving organizational knowledge.
- Constructing a structured knowledge package.
- Performing AI-assisted message understanding.
- Parsing and validating AI-generated responses.
- Updating conversation records in the CRM.
- Determining whether human intervention is required.
- Triggering the Escalation Handler where applicable.
- Returning structured AI understanding results.

---

### Workflow Objectives

The AI Understanding Engine is designed to support:

- Context-aware customer assistance.
- Consistent interpretation of customer inquiries.
- Knowledge-informed response generation.
- Cross-channel conversation continuity.
- Structured AI response processing.
- Escalation-aware customer communication.
- Appropriate human intervention.
- Centralized conversation intelligence.
- Traceable customer support decisions.
- Modular integration with downstream workflows.

The workflow is intended to assist customer support
operations rather than replace human judgment in
every customer interaction.

---

### High-Level Workflow Architecture

```mermaid
flowchart TD

    A[Central Customer Identification and CRM]
    B[Receive Customer Context]
    C[Retrieve Conversation History]
    D[Check Escalation Information]
    E{Existing Escalation Route?}
    F[Prepare Existing Escalation Response]
    G[Update Existing Escalation Conversation]
    H[Prepare Conversation Context]
    I[Retrieve Knowledge Base]
    J[Build Knowledge Package]
    K[OpenAI Message Understanding]
    L[Parse and Validate AI Response]
    M[Update Conversation CRM]
    N{Requires Human Escalation?}
    O[Trigger Escalation Handler]
    P[AI Response Ready]
    Q[Return AI Understanding]

    A --> B
    B --> C
    C --> D
    D --> E

    E -->|Yes| F
    F --> G
    G --> Q

    E -->|No| H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N

    N -->|Yes| O
    N -->|No| P

    O --> Q
    P --> Q
```

The architecture illustrates the principal processing
routes represented in the implemented workflow.

Existing escalation handling and new AI-assisted
message processing are represented as separate
conditional routes.

---

### Workflow Node Breakdown

The workflow contains the following principal nodes
visible within the implemented n8n architecture.

| No. | Workflow Node | Primary Responsibility |
|---|---|---|
| 1 | Receive Customer Context | Receive structured customer information and incoming message context |
| 2 | Get Last 10 Conversations | Retrieve recent conversation records from the CRM |
| 3 | Check Escalation Status | Retrieve applicable customer escalation information |
| 4 | Check Current Message Relevance | Evaluate the current message against available escalation context |
| 5 | Is Customer Currently Escalated? | Determine the applicable conditional processing route |
| 6 | Return Blocked Response - Escalation | Prepare an escalation-aware response for the applicable existing escalation route |
| 7 | Update Existing Escalation Conversation | Update the associated conversation record |
| 8 | Format Conversation History | Prepare retrieved conversation history for AI processing |
| 9 | Get Knowledge Base | Retrieve available organizational knowledge records |
| 10 | Build Knowledge Package | Construct structured knowledge context for AI understanding |
| 11 | Call OpenAI - Understand Message | Perform AI-assisted message understanding |
| 12 | Parse and Validate AI Response | Process and validate the returned AI response structure |
| 13 | Update Conversation With AI Understanding | Record AI understanding results in the CRM |
| 14 | Requires Human Escalation? | Evaluate whether human intervention is required |
| 15 | Trigger Escalation Handler | Invoke the separate escalation-processing workflow |
| 16 | AI Response Ready (Phase 5) | Represent the non-escalation response-ready route |
| 17 | Return AI Understanding | Return structured processing results to the calling workflow |

Node descriptions summarize their principal functional
responsibilities rather than reproduce their complete
internal configurations.

---

### Workflow Processing Logic

```mermaid
flowchart TD

    A[Receive Customer Context]
    B[Get Last 10 Conversations]
    C[Check Escalation Status]
    D[Check Current Message Relevance]
    E{Is Customer Currently Escalated?}

    F[Return Blocked Response - Escalation]
    G[Update Existing Escalation Conversation]

    H[Format Conversation History]
    I[Get Knowledge Base]
    J[Build Knowledge Package]
    K[Call OpenAI - Understand Message]
    L[Parse and Validate AI Response]
    M[Update Conversation With AI Understanding]
    N{Requires Human Escalation?}
    O[Trigger Escalation Handler]
    P[AI Response Ready - Phase 5]
    Q[Return AI Understanding]

    A --> B --> C --> D --> E

    E -->|True| F
    F --> G
    G --> Q

    E -->|False| H
    H --> I --> J --> K --> L --> M --> N

    N -->|True| O
    N -->|False| P

    O --> Q
    P --> Q
```

The workflow implements conditional processing based
on customer context, escalation information, and
AI-assisted message understanding.

The diagram represents the principal visible node
connections and does not reproduce every internal
expression, validation rule, or configuration detail.

---

### Customer Context and Conversation Intelligence

Customer context provides the foundation for
AI-assisted message processing.

The workflow receives customer information from the
Central Customer Identification and CRM component
and retrieves recent conversation records.

This approach allows available historical information
to contribute to the understanding of a new customer
message.

```mermaid
flowchart TD

    A[Incoming Customer Context]
    B[Customer Identity]
    C[Current Message]
    D[Communication Channel]
    E[Recent Conversation History]
    F[Escalation Information]
    G[Structured Processing Context]
    H[AI Understanding]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F

    B --> G
    C --> G
    D --> G
    E --> G
    F --> G

    G --> H
```

The implemented workflow includes a conversation
retrieval node named Get Last 10 Conversations.

The availability and completeness of historical
context depend on the customer records and conversation
data available within the CRM.

This design supports contextual continuity but does
not imply unlimited conversation memory or guaranteed
retrieval of every historical interaction.

---

### Existing Escalation Awareness

The workflow checks escalation information before
continuing through the standard AI understanding route.

This design supports coordination between automated
customer assistance and human-managed support cases.

The current message relevance check contributes to
the conditional processing decision.

Where the existing escalation route applies, the
workflow prepares an escalation-aware response,
updates the relevant conversation record, and returns
the processing result.

```mermaid
flowchart TD

    A[Incoming Customer Message]
    B[Retrieve Escalation Information]
    C[Check Current Message Relevance]
    D{Existing Escalation Route Applies?}
    E[Prepare Escalation-Aware Response]
    F[Update Conversation Record]
    G[Return Processing Result]
    H[Continue AI Understanding]

    A --> B --> C --> D

    D -->|Yes| E
    E --> F --> G

    D -->|No| H
```

This architecture is intended to reduce inappropriate
automated handling of messages associated with
applicable existing human support cases.

It does not independently guarantee that every
possible duplicate escalation or conflicting response
will be prevented.

---

### Knowledge Base Integration

The AI Understanding Engine retrieves organizational
knowledge from the Google Sheets knowledge base.

The retrieved information is prepared into a
structured knowledge package before being supplied
to the AI understanding component.

The NovaMind Academy knowledge context includes
information relating to:

- Course offerings.
- Course descriptions.
- Course pricing.
- Course duration.
- Enrollment-related inquiries.
- Customer support information.
- Refund policy information.
- Available organizational guidance.

```mermaid
flowchart TD

    A[Google Sheets Knowledge Base]
    B[Get Knowledge Base]
    C[Build Knowledge Package]
    D[Available Conversation Context]
    E[Current Customer Message]
    F[AI Processing Input]
    G[OpenAI Message Understanding]

    A --> B --> C
    C --> F
    D --> F
    E --> F
    F --> G
```

The knowledge integration is intended to support
responses informed by available organizational
information.

The accuracy and completeness of generated responses
remain dependent on the quality of the knowledge
records, prompt configuration, AI output, and
applicable validation logic.

Knowledge retrieval alone does not guarantee
factually correct responses in every situation.

---

### AI Understanding and Response Processing

The workflow integrates OpenAI to assist with
interpreting incoming customer messages.

Available customer context, conversation history,
and organizational knowledge contribute to the
AI processing input.

The AI understanding process supports structured
outputs associated with customer message interpretation,
response preparation, and escalation classification.

Representative processing attributes include:

| Attribute | Purpose |
|---|---|
| Intent | Identify the nature of the customer inquiry |
| Urgency | Represent the assessed priority of the message |
| Sentiment | Represent the assessed customer sentiment |
| Suggested Response | Provide a proposed customer-facing response |
| Requires Human | Indicate whether human intervention is required |
| Escalation Type | Represent the applicable escalation classification |

The returned AI response is processed through the
Parse and Validate AI Response node before downstream
conversation updates and conditional escalation routing.

```mermaid
flowchart TD

    A[Customer Message]
    B[Conversation History]
    C[Knowledge Package]
    D[OpenAI Understanding]
    E[Structured AI Output]
    F[Parse and Validate AI Response]
    G[Update Conversation CRM]
    H[Evaluate Human Escalation Requirement]

    A --> D
    B --> D
    C --> D

    D --> E --> F --> G --> H
```

AI-generated classifications and suggested responses
are treated as workflow processing outputs rather
than independently verified facts.

---

### Human Escalation Decision Architecture

Following AI response processing and CRM updates,
the workflow evaluates whether the customer inquiry
requires human intervention.

Where the escalation condition is satisfied, the
workflow invokes the separate Escalation Handler.

Where human intervention is not required, the
workflow follows the AI Response Ready route.

Both routes converge at the Return AI Understanding
node.

```mermaid
flowchart TD

    A[Validated AI Understanding]
    B[Update Conversation Record]
    C{Requires Human Escalation?}
    D[Trigger Escalation Handler]
    E[Human Escalation Processing]
    F[AI Response Ready]
    G[Return AI Understanding]

    A --> B --> C

    C -->|Yes| D
    D -.-> E
    D --> G

    C -->|No| F
    F --> G
```

The Escalation Handler operates as a separate
workflow component.

The AI Understanding Engine determines the
applicable escalation route and initiates the
integration where required.

Human support case management, notification handling,
assignment, resolution, and reopening are documented
within their respective system components.

---

### CRM Synchronization

The AI Understanding Engine integrates with the
centralized Google Sheets CRM to retrieve historical
information and record applicable processing results.

Its CRM-related responsibilities include:

- Retrieving recent conversation records.
- Retrieving escalation information.
- Retrieving organizational knowledge.
- Updating existing escalation-related conversations.
- Recording AI understanding results.
- Supporting traceability of customer message processing.

Representative conversation record attributes
associated with AI processing include:

| CRM Attribute | Functional Purpose |
|---|---|
| Message_ID | Identify the applicable conversation record |
| Intent | Record the interpreted customer inquiry |
| AI_Response | Store the suggested AI response |
| Response_Status | Represent the applicable processing status |
| Handled_By | Indicate the applicable handling responsibility |
| Context_Used | Represent the applicable context usage |
| Escalation_Flag | Record the applicable escalation indication |

The CRM provides centralized visibility into
customer communication and AI-assisted processing.

The Google Sheets implementation is a functional
prototype data-management solution and does not
provide all the transactional guarantees associated
with a dedicated production database.

---

### Visual Evidence

Due to the width and complexity of the implemented
AI Understanding Engine, visual evidence is presented
using one complete architecture screenshot and two
detailed component screenshots.

#### Figure 4A — Complete Workflow Architecture

![NovaMind Academy AI Understanding Engine complete workflow](04-ai-understanding-engine.png)

*Figure 4A — Complete NovaMind Academy AI Understanding
Engine workflow illustrating customer context retrieval,
conversation history processing, existing escalation
awareness, knowledge integration, OpenAI message
understanding, CRM updates, conditional human escalation,
and structured response return.*

**Evidence Status:** Reviewed, sanitized, and published.

[View full-resolution workflow screenshot](04-ai-understanding-engine.png)

---

#### Figure 4B — Customer Context and Escalation Check

![NovaMind Academy customer context and escalation check](04a-customer-context-and-escalation-check.png)

*Figure 4B — Detailed customer context and escalation
assessment components illustrating customer context
reception, recent conversation retrieval, escalation
status checking, current message relevance evaluation,
and conditional processing.*

**Evidence Status:** Reviewed and published.

[View full-resolution customer context and escalation check screenshot](04a-customer-context-and-escalation-check.png)

---

#### Figure 4C — AI Understanding and Escalation Decision

![NovaMind Academy AI understanding and escalation decision](04b-ai-understanding-and-escalation-decision.png)

*Figure 4C — Detailed AI understanding and conditional
escalation components illustrating conversation history
formatting, knowledge retrieval, knowledge package
preparation, OpenAI integration, AI response validation,
CRM updates, human escalation decisions, and structured
processing result return.*

**Evidence Status:** Reviewed, sanitized, and published.

[View full-resolution AI understanding and escalation decision screenshot](04b-ai-understanding-and-escalation-decision.png)

---

### Demonstrated Capabilities

The published visual evidence illustrates the
following implemented architectural capabilities:

- Centralized AI-assisted message processing.
- Structured customer context reception.
- Recent conversation history retrieval.
- Existing escalation information retrieval.
- Current message relevance evaluation.
- Conditional escalation-aware processing.
- Knowledge base integration.
- Structured knowledge package preparation.
- OpenAI integration.
- AI response parsing and validation.
- Conversation record updates.
- Conditional human escalation initiation.
- Non-escalation response preparation.
- Structured processing result return.
- Modular workflow integration.

The screenshots demonstrate the implemented workflow
structure and visible node relationships.

They do not independently establish successful
execution of every possible processing scenario.

Execution-based validation is addressed separately
within the project's testing documentation.

---

### Integration Architecture

```mermaid
flowchart TD

    A[Website Chat]
    B[Email Intake]
    C[WhatsApp Intake]
    D[Central Customer Identification and CRM]
    E[AI Understanding Engine]
    F[(Google Sheets CRM)]
    G[(Knowledge Base)]
    H[OpenAI]
    I[Escalation Handler]
    J[Human Support Operations]
    K[Response Delivery Router]
    L[Applicable Communication Channel]

    A --> D
    B --> D
    C --> D

    D --> E
    E --> D

    F --> E
    E --> F
    G --> E

    E --> H
    H --> E

    E -->|Where Required| I
    I --> J

    D -->|Eligible Responses| K
    K --> L
```

The integration diagram provides a simplified
architectural representation of the AI Understanding
Engine and its relationships with other system
components.

The AI Understanding Engine receives customer context
from the centralized CRM workflow and returns
structured processing results to the calling workflow.

It integrates with OpenAI and Google Sheets during
message understanding and invokes the Escalation
Handler where applicable.

Channel-specific response delivery is coordinated
through the appropriate calling and response-delivery
components rather than being performed directly
by the AI Understanding Engine.

---

### Business and Operational Significance

The AI Understanding Engine is designed to address
common customer support challenges associated with
fragmented communication, repetitive inquiries,
inconsistent information, and delayed escalation.

| Operational Challenge | Implemented Approach | Intended Business Value |
|---|---|---|
| Isolated customer interactions | Recent conversation history retrieval | Improved contextual continuity |
| Repetitive customer inquiries | Knowledge-informed AI assistance | Reduced repetitive manual processing |
| Inconsistent customer information | Centralized knowledge retrieval | More consistent support information |
| Unstructured message interpretation | AI-assisted understanding | Improved inquiry classification |
| Delayed identification of complex cases | Conditional escalation assessment | Earlier identification of human support requirements |
| Conflicting automated and human handling | Existing escalation awareness | Improved coordination of support responsibilities |
| Limited processing visibility | CRM conversation updates | Improved operational traceability |
| Tightly coupled automation | Modular workflow integration | Improved maintainability |

These benefits represent the intended operational
value of the implemented architecture.

No production-level reductions in response time,
support costs, manual workload, or escalation rates
are claimed without measured operational evidence.

---

### Human-in-the-Loop Design Significance

The workflow demonstrates an architectural approach
in which AI-assisted processing and human support
operate as complementary components.

Routine inquiries may proceed through the automated
response-ready route.

Cases classified as requiring human intervention
are directed toward the separate escalation-processing
component.

Applicable existing escalation cases follow a
dedicated processing route.

This separation supports:

- Human oversight of complex customer cases.
- More structured escalation decisions.
- Clearer separation of support responsibilities.
- Contextual continuity during customer interactions.
- Traceable AI-assisted processing.
- Integration with human-managed case operations.

The architecture is intended to support responsible
AI-assisted customer service rather than unrestricted
autonomous customer support.

---

### Security and Privacy Considerations

The published workflow screenshots have been
prepared for public portfolio documentation.

Selected HTTP integration details have been visually
masked, and the original browser address bar has
been excluded from the published images.

The visual evidence does not intentionally expose:

- API authentication tokens.
- OpenAI API keys.
- Private webhook endpoint addresses.
- Google Sheets document identifiers.
- Internal credential configurations.
- Customer conversation payloads.
- Customer email addresses or telephone numbers.

The screenshots illustrate workflow architecture
without requiring disclosure of private integration
configuration.

Public screenshot sanitization is not equivalent
to a comprehensive security audit of the underlying
automation environment.

Production deployment would require additional
security, access-control, privacy, reliability,
and monitoring considerations.

---

### Evidence Scope and Limitations

The published visual evidence represents the
implemented workflow architecture within the
NovaMind Academy functional prototype.

The screenshots demonstrate visible workflow nodes,
conditional branches, and integration relationships.

They do not independently verify:

- Every internal node configuration.
- Every AI-generated response.
- Every escalation classification.
- Every conversation history retrieval scenario.
- Every error-handling condition.
- Production-level availability.
- Production-level scalability.
- Complete prevention of duplicate escalations.
- Guaranteed factual accuracy of AI responses.
- Measured operational performance improvements.

The workflow should therefore be evaluated alongside
the project architecture, implementation documentation,
and controlled testing evidence.

---

### Related Project Documentation

- [System Architecture](../../documentation/system-architecture.md)
- [Workflow Guide](../../documentation/workflow-guide.md)
- [CRM Data Model](../../documentation/crm-data-model.md)
- [Escalation Lifecycle](../../documentation/escalation-lifecycle.md)
- [Testing and Validation](../../documentation/testing-and-validation.md)
- [Setup Guide](../../documentation/setup-guide.md)
- [Main Project README](../../README.md)

---
## Related Documentation

- [System Architecture](../../documentation/system-architecture.md)
- [Workflow Guide](../../documentation/workflow-guide.md)
- [Testing and Validation](../../documentation/testing-and-validation.md)
- [Workflow Exports](../../workflows/)

---

[Return to Screenshots and Visual Evidence](../README.md)

[Return to Project README](../../README.md)
