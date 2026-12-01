
# NovaMind Academy — Workflow Guide

## 1. Introduction

This document provides a technical and operational guide to the seven modular n8n workflows that power the NovaMind Academy AI-Powered Multi-Channel Customer Support and Human Escalation System.

The workflows integrate customer communication channels, centralized customer relationship management, AI-powered message understanding, knowledge-based responses, automated escalation, response delivery, and human support case management.

Each workflow has a defined responsibility within the overall system architecture.

For a high-level architectural overview, see the [System Architecture](system-architecture.md) document.

---

## 2. Workflow Directory

| ID | Workflow | Primary Responsibility | Trigger |
| --- | --- | --- | --- |
| 01 | [Email Intake](../workflows/01-email-intake.json) | Receive and normalize customer emails | Gmail Trigger |
| 02 | [WhatsApp Intake](../workflows/02-whatsapp-intake.json) | Receive, validate, and normalize WhatsApp messages | Webhook |
| 03 | [Central Customer Identification and CRM](../workflows/03-central-customer-identification-crm.json) | Identify customers, maintain CRM records, and coordinate processing | Webhook |
| 04 | [AI Understanding Engine](../workflows/04-ai-understanding-engine.json) | Understand messages, generate responses, and classify escalation requirements | Webhook |
| 05 | [Escalation Handler](../workflows/05-escalation-handler.json) | Manage escalation records and internal notifications | Webhook |
| 06 | [Response Delivery Router](../workflows/06-response-delivery-router.json) | Deliver eligible responses through supported channels | Webhook |
| 07 | [Human Support Dashboard API](../workflows/07-human-support-dashboard-api.json) | Support human-led escalation case management | Webhook |

The numerical naming convention reflects the logical organization of the workflows rather than a mandatory execution sequence.

---

## 3. Workflow Integration Overview

```mermaid
flowchart TD
    A[Email] --> D[01 Email Intake]
    B[WhatsApp] --> E[02 WhatsApp Intake]
    C[Website Chat] --> F[03 Central CRM]
    D --> F
    E --> F
    F --> G[04 AI Engine]
    G --> H{Human Review?}
    H -->|Yes| I[05 Escalation Handler]
    H -->|No| J[Eligible AI Response]
    J --> F
    F --> K[06 Delivery Router]
    K --> L[Customer Response]
    I --> M[Support Notification]
    I --> N[Escalation Records]
    O[Lovable Dashboard] <--> P[07 Dashboard API]
    P <--> N
```

This diagram represents the logical relationships between the workflows.

Actual response paths depend on the communication channel, AI understanding results, existing escalation context, and delivery eligibility.

---

## 4. Workflow 01 — Email Intake

### Overview

The Email Intake workflow receives customer emails and converts them into a standardized message structure for centralized processing.

**Workflow file:** [01-email-intake.json](../workflows/01-email-intake.json)

**Node count:** 5

### Trigger

The workflow uses a Gmail Trigger configured to check for incoming emails every minute.

The Gmail label configuration determines which messages are eligible for processing.

### Input

- Incoming email content.
- Sender name.
- Sender email address.
- Email subject.
- Message timestamp.
- Available email message identifiers.

### Processing Logic

| Node | Responsibility |
| --- | --- |
| Receive Customer Email | Detects incoming customer emails |
| Extract and Normalise Email Fields | Extracts and standardizes email information |
| Generate Message ID and Build Envelope | Generates a message identifier and prepares the normalized message |
| Central Customer ID Workflow | Sends the normalized message to the central CRM workflow |
| Send to Central AI (Phase 3) | Provides a no-operation endpoint in the intake workflow |

The final no-operation node does not independently invoke the AI engine. AI processing is coordinated by the central CRM workflow.

### Output

A standardized customer message package containing available customer identifiers, message content, channel information, timestamps, and message identifiers.

### Integrations

- Gmail.
- n8n HTTP Request.
- Central Customer Identification and CRM workflow.

### Configuration Requirements

- Valid Gmail credentials.
- Appropriate Gmail label configuration.
- Correct central CRM webhook endpoint.

### Business Value

- Reduces manual email intake activities.
- Standardizes customer email information.
- Connects email communication to centralized customer support processing.

---

## 5. Workflow 02 — WhatsApp Intake

### Overview

The WhatsApp Intake workflow receives incoming WhatsApp messages, validates their eligibility, and prepares them for centralized customer processing.

**Workflow file:** [02-whatsapp-intake.json](../workflows/02-whatsapp-intake.json)

**Node count:** 5

### Trigger

An incoming webhook receives message events from the configured WhatsApp integration.

### Input

- WhatsApp event payload.
- Sender name.
- Sender phone number or available sender identifier.
- Message content.
- Message type.
- Message timestamp.
- Sender and group information.

### Processing Logic

| Node | Responsibility |
| --- | --- |
| Receive WhatsApp Message | Receives incoming webhook events |
| Is Valid Incoming Customer Message? | Checks whether the event represents an eligible customer message |
| Normalize WhatsApp Data | Extracts and standardizes WhatsApp message fields |
| Generate Message ID and Build Envelope | Creates the standardized message package |
| Central Customer ID Workflow | Forwards the message to the central CRM workflow |

### Message Validation Rules

The workflow checks that:

- The message is not a group message.
- The message type is text.
- The message contains non-empty text.
- The message was not sent by the connected account itself.

These checks help prevent irrelevant events and outgoing messages from entering the customer support workflow.

### Output

A normalized WhatsApp message package containing customer identification information, message content, channel details, and message identifiers.

### Integrations

- WhatsApp API.
- n8n Webhook.
- Central Customer Identification and CRM workflow.

### Configuration Requirements

- A configured WhatsApp provider.
- A valid incoming webhook endpoint.
- The correct central CRM endpoint.
- Appropriate webhook authentication safeguards.

### Business Value

- Centralizes WhatsApp customer communication.
- Reduces unnecessary message processing.
- Supports consistent customer identification across channels.

---

## 6. Workflow 03 — Central Customer Identification and CRM

### Overview

This workflow serves as the central coordination layer for customer identification, CRM management, AI processing, and eligible response delivery.

**Workflow file:** [03-central-customer-identification-crm.json](../workflows/03-central-customer-identification-crm.json)

**Node count:** 17

### Trigger

A webhook receives normalized customer messages.

Website live chat connects directly to this workflow, while email and WhatsApp messages arrive through their dedicated intake workflows.

### Input

- Customer name.
- Customer email address.
- Customer phone number.
- Current communication channel.
- Message content.
- Message identifier.
- Session information.
- Message timestamp.

### Customer Identification Logic

```mermaid
flowchart TD
    A[Incoming Message] --> B[Extract Identifiers]
    B --> C[Search Email]
    C --> D{Email Match?}
    D -->|Yes| E[Update Customer]
    D -->|No| F[Search Phone]
    F --> G{Phone Match?}
    G -->|Yes| E
    G -->|No| H[Create Customer]
    E --> I[Build Context]
    H --> I
    I --> J[Log Conversation]
    J --> K[AI Engine]
```

The workflow prioritizes available email matching before attempting phone-based identification.

When no matching customer is identified, a new customer record is created.

### Key Processing Components

| Component | Responsibility |
| --- | --- |
| Extract Lookup Fields | Prepares customer identification fields |
| Search Customer By Email | Searches existing customer records |
| Search Customer By Phone | Performs alternative phone-based lookup |
| Update Existing Customer Record | Maintains existing customer information |
| Generate New Customer ID | Creates a customer identifier |
| Create New Customer Record | Registers a new customer in the CRM |
| Build Customer Context | Prepares structured customer information |
| Log Conversation to CRM | Records the incoming interaction |
| AI Understanding Engine | Invokes centralized AI processing |
| Prepare Response Delivery Package | Prepares eligible responses for delivery |
| Should Deliver AI Response? | Evaluates delivery eligibility |
| Send to Response Delivery Router | Forwards eligible response packages |
| Return Customer Profile to Channel | Returns the processing outcome |

### CRM Operations

The workflow interacts with the Customers and Conversations sheets.

Supported operations include:

- Customer lookup.
- Customer record creation.
- Customer profile updates.
- Interaction tracking.
- Conversation logging.
- Customer context preparation.

### Response Coordination

The workflow evaluates the AI understanding result before forwarding a response to the delivery router.

Escalation-related outcomes are handled according to the applicable workflow route rather than being treated as ordinary automated responses.

### Output

- Identified or newly created customer profile.
- Structured customer context.
- Recorded conversation.
- AI understanding result.
- Eligible response delivery package or controlled processing outcome.

### Integrations

- Google Sheets.
- AI Understanding Engine.
- Response Delivery Router.
- Website live chat.
- Email Intake workflow.
- WhatsApp Intake workflow.

### Business Value

- Establishes centralized customer records.
- Reduces fragmented customer information.
- Supports cross-channel conversation continuity.
- Separates customer identification from AI processing.

### Operational Consideration

Customer matching depends on the availability and consistency of customer identifiers.

The prototype includes phone normalization assumptions that should be reviewed when adapting the system to other countries or numbering formats.

---

## 7. Workflow 04 — AI Understanding Engine

### Overview

The AI Understanding Engine transforms customer messages and available customer context into structured support decisions.

**Workflow file:** [04-ai-understanding-engine.json](../workflows/04-ai-understanding-engine.json)

**Node count:** 17

### Trigger

A webhook receives structured customer context from the central CRM workflow.

### Input

- Customer profile.
- Current customer message.
- Customer identifier.
- Message identifier.
- Current communication channel.
- Conversation context.
- Available escalation information.

### Processing Responsibilities

| Component | Responsibility |
| --- | --- |
| Receive Customer Context | Receives the customer context package |
| Get Last 10 Conversations | Retrieves relevant customer conversation records |
| Format Conversation History | Prepares conversation context |
| Check Escalation Status | Retrieves existing escalation information |
| Check Current Message Relevance | Evaluates the current message against available context |
| Is Customer Currently Escalated? | Determines whether existing escalation context affects automated handling |
| Get Knowledge Base | Retrieves business reference information |
| Build Knowledge Package | Prepares knowledge-grounded AI context |
| Call OpenAI - Understand Message | Generates structured AI understanding |
| Parse and Validate AI Response | Validates and normalizes the AI output |
| Update Conversation With AI Understanding | Records AI understanding results |
| Requires Human Escalation? | Evaluates human intervention requirements |
| Trigger Escalation Handler | Sends eligible escalation requests |
| Return AI Understanding | Returns the processing outcome |

### AI Understanding Dimensions

The engine evaluates customer messages using structured support dimensions, including:

- Customer intent.
- Message urgency.
- Customer sentiment.
- Suggested customer response.
- Required handling.
- Human intervention requirements.
- Escalation type.

### Knowledge-Grounded Responses

The AI engine uses available Academy knowledge base information to support responses about courses, enrollment, pricing, policies, and customer support information.

The knowledge package helps reduce reliance on unsupported AI-generated information.

### Existing Escalation Awareness

The workflow evaluates existing escalation context before allowing unrestricted automated handling.

When an applicable escalation blocks normal AI handling, the workflow can return a controlled escalation-related response and update the relevant conversation record.

### AI Decision Flow

```mermaid
flowchart TD
    A[Customer Context] --> B[Conversation History]
    B --> C[Escalation Check]
    C --> D{Block AI Handling?}
    D -->|Yes| E[Controlled Outcome]
    D -->|No| F[Knowledge Base]
    F --> G[OpenAI]
    G --> H[Validate Output]
    H --> I{Human Review?}
    I -->|Yes| J[Escalation Handler]
    I -->|No| K[AI Response]
```

This diagram summarizes the primary decision logic. Supported invalid-output conditions are handled through workflow validation and fallback rules.

### Output

Structured AI understanding information, including response content, classification results, handling requirements, and escalation-related information.

### Integrations

- OpenAI.
- Google Sheets.
- Central Customer Identification and CRM workflow.
- Escalation Handler.

### Business Value

- Supports automated handling of routine inquiries.
- Maintains context-aware customer communication.
- Identifies issues requiring human attention.
- Records structured customer understanding for operational visibility.

### Operational Consideration

AI-generated responses remain subject to workflow validation, knowledge quality, and predefined business rules.

Comprehensive protection against incorrect AI responses, prompt injection, and external API failures requires additional production safeguards.

---

## 8. Workflow 05 — Escalation Handler

### Overview

The Escalation Handler manages customer issues requiring human intervention and coordinates escalation records, customer support context, and internal notifications.

**Workflow file:** [05-escalation-handler.json](../workflows/05-escalation-handler.json)

**Node count:** 18

### Trigger

A webhook receives structured escalation requests from the AI Understanding Engine.

### Input

- Customer identifier.
- Message identifier.
- Customer information.
- Current customer issue.
- AI understanding results.
- Escalation classification.
- Available conversation context.

### Processing Responsibilities

| Component | Responsibility |
| --- | --- |
| Receive Escalation Request | Receives the escalation package |
| Get Full Conversation History | Retrieves customer conversation records |
| Get Customer Profile | Retrieves customer information |
| Build Escalation Summary | Prepares relevant escalation context |
| Find Existing Issue Escalation | Searches for an existing related escalation |
| Determine Escalation Record Action | Determines the appropriate record handling action |
| Route by Escalation Record Action | Routes escalation record processing |
| Create New Escalation Record | Creates a new escalation case |
| Update Existing Escalation Record | Updates an existing case |
| Update Customer Escalation Status | Maintains customer escalation information |
| Route By Escalation Type | Selects the applicable notification route |
| Update Conversation Escalation Flag | Records escalation information in the conversation |
| Confirm Escalation Processed | Returns the escalation processing outcome |

### Escalation Record Management

The workflow evaluates existing issue escalation information before determining whether to create or update an escalation record.

An identity review notification path is also available for supported cases requiring additional review.

These mechanisms help reduce unnecessary duplicate escalation records.

### Escalation Categories

| Category | Purpose |
| --- | --- |
| Immediate | Issues classified as requiring prompt human attention |
| Conditional | Issues requiring review according to applicable conditions |
| Retry | Issues classified for retry-related escalation handling |
| Default | Fallback notification routing |

These categories represent workflow routing and notification classifications.

They do not independently guarantee a particular response time, retry schedule, or service-level agreement.

### Internal Notifications

Gmail is used to notify the support team through the applicable escalation notification route.

Notifications provide relevant customer and issue context to support human investigation.

### Output

- Escalation processing outcome.
- New or updated escalation record where applicable.
- Updated customer escalation information.
- Updated conversation escalation information.
- Internal support notification where applicable.

### Integrations

- Google Sheets.
- Gmail.
- AI Understanding Engine.
- Human Support Dashboard API through shared CRM records.

### Business Value

- Supports structured human intervention.
- Reduces fragmented escalation handling.
- Provides support agents with relevant customer context.
- Improves operational visibility into unresolved customer issues.

---

## 9. Workflow 06 — Response Delivery Router

### Overview

The Response Delivery Router separates customer response generation from channel-specific delivery.

It receives structured response packages, evaluates delivery eligibility, and routes supported responses to the appropriate communication channel.

**Workflow file:** [06-response-delivery-router.json](../workflows/06-response-delivery-router.json)

**Node count:** 34

### Trigger

A webhook receives a response delivery package.

### Input

- Customer identifier.
- Message identifier.
- Communication channel.
- Suggested response.
- Customer email or phone information.
- Response status.
- Escalation-related information.

### Processing Responsibilities

| Component | Responsibility |
| --- | --- |
| Receive Response Package | Receives the delivery request |
| Validate and Prepare Delivery | Validates and prepares the response package |
| Is Response Eligible for Delivery? | Checks whether delivery is permitted |
| Route By Source Channel | Selects the appropriate communication route |
| Format Chat Response | Prepares website chat response content |
| Format Email Response | Prepares email response content |
| Has Valid Email Address? | Checks email delivery requirements |
| Send Email Response | Sends eligible email responses through Gmail |
| Format WhatsApp Response | Prepares WhatsApp response content |
| Send WhatsApp Message via WSAPI. | Sends eligible WhatsApp messages through the configured API |
| Delivery Logging Nodes | Record supported delivery outcomes in the CRM |
| Acknowledgment Nodes | Return route-specific processing outcomes |

### Channel Routing

```mermaid
flowchart TD
    A[Response Package] --> B[Validate Package]
    B --> C{Eligible?}
    C -->|No| D[Blocked Outcome]
    C -->|Yes| E{Source Channel}
    E -->|Chat| F[Chat Response]
    E -->|Email| G[Email Validation]
    E -->|WhatsApp| H[Phone Validation]
    E -->|Unknown| I[Error Handling]
    G --> J[Gmail]
    H --> K[WhatsApp API]
    F --> L[Delivery Logging]
    J --> L
    K --> L
```

The diagram summarizes the primary channel delivery routes.

Additional acknowledgment, failure handling, and escalation-related branches exist in the exported workflow.

### Website Chat Delivery

The chat route formats response information for the website interface and supports delivery logging.

The website chat uses webhook response information rather than requiring a separate external messaging provider.

### Email Delivery

The email route:

- Formats the customer response.
- Validates the available email address.
- Sends the response through Gmail when eligible.
- Records supported success or failure outcomes.
- Returns the applicable acknowledgment.

### WhatsApp Delivery

The WhatsApp route:

- Formats the response.
- Checks the required phone information.
- Sends the message through the configured WhatsApp API.
- Records supported delivery or failure outcomes.
- Returns the applicable acknowledgment.

### Failure Handling

The workflow includes branches for supported conditions such as:

- Blocked response delivery.
- Missing customer email address.
- Missing customer phone information.
- Gmail delivery failure.
- WhatsApp send failure.
- Unknown communication channel.
- Escalation alert failure.

A successful workflow acknowledgment does not necessarily confirm that an external messaging provider delivered a message to the final recipient.

### Output

- Channel-specific response.
- Delivery processing outcome.
- CRM delivery status updates.
- Route-specific acknowledgment.

### Integrations

- Gmail.
- WhatsApp API.
- Google Sheets.
- Website live chat.
- Central Customer Identification and CRM workflow.

### Business Value

- Supports consistent response routing.
- Separates AI understanding from communication delivery.
- Provides visibility into supported delivery outcomes.
- Reduces unnecessary delivery attempts.

---

## 10. Workflow 07 — Human Support Dashboard API

### Overview

The Human Support Dashboard API connects the Lovable human support dashboard to the centralized escalation records.

It enables support agents to retrieve, manage, and update escalated customer cases.

**Workflow file:** [07-human-support-dashboard-api.json](../workflows/07-human-support-dashboard-api.json)

**Node count:** 36

### Trigger

An authenticated webhook receives dashboard API requests.

### Input

Depending on the requested action, the API receives information such as:

- Dashboard action.
- Escalation identifier.
- Agent assignment information.
- Requested escalation status.
- Resolution notes.
- Reopening reason.

### Supported Dashboard Operations

| Operation | Responsibility |
| --- | --- |
| List Escalations | Retrieves escalation cases |
| Get Escalation | Retrieves an individual escalation record |
| Assign or Reassign Agent | Updates the responsible support agent |
| Update Status | Updates the escalation status |
| Resolve Escalation | Records resolution information |
| Reopen Escalation | Reopens an eligible resolved case with a documented reason |

### Request Processing

```mermaid
flowchart TD
    A[Lovable Dashboard] --> B[Dashboard API]
    B --> C[Validate Request]
    C --> D{Valid Request?}
    D -->|No| E[Validation Error]
    D -->|Yes| F[Route Action]
    F --> G[Retrieve Cases]
    F --> H[Assign Agent]
    F --> I[Update Status]
    F --> J[Resolve Case]
    F --> K[Reopen Case]
    G --> L[CRM]
    H --> L
    I --> L
    J --> L
    K --> L
    L --> M[API Response]
```

### Key Processing Components

| Component | Responsibility |
| --- | --- |
| Receive Dashboard Request | Receives the API request |
| Validate Dashboard Request | Validates supported request information |
| Dashboard Request Valid | Determines whether processing can continue |
| Route Dashboard Action | Selects the requested dashboard operation |
| Get All Escalations | Retrieves escalation records |
| Get One Escalation | Retrieves individual case information |
| Assignment Processing Nodes | Update agent assignment |
| Update Escalation Status | Updates case status |
| Update Escalation Resolution | Records resolution information |
| Update Reopened Escalation | Updates an eligible reopened case |
| Response Formatting Nodes | Prepare structured API responses |
| Webhook Response Nodes | Return the applicable processing result |

### Escalation Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress: Agent begins handling
    Open --> Resolved: Case resolved
    InProgress --> Resolved: Resolution recorded
    Resolved --> Open: Reopened with reason
```

Agent assignment and reassignment are separate actions from escalation status transitions.

### Resolution Management

The resolution operation supports recording resolution notes and updating the escalation record to reflect the resolved state.

### Reopening Management

The reopening operation evaluates the existing escalation state before applying the requested change.

Supported reopening behavior includes:

- Returning the case to an open state.
- Recording the reopening reason.
- Clearing the previous resolved timestamp.
- Preserving relevant historical resolution and assignment information.

### Validation and Security

The API includes header authentication and request validation mechanisms.

The reopening route also includes checks for missing escalation records, already-open cases, and resolved-case eligibility.

Production deployment would require additional role-based authorization, secure frontend integration, audit logging, and comprehensive action-specific validation.

### Output

- Escalation list or individual case information.
- Updated escalation record.
- Structured success response.
- Applicable validation or error response.

### Integrations

- Lovable human support dashboard.
- Google Sheets.
- n8n Webhook API.

### Business Value

- Provides human agents with centralized escalation visibility.
- Supports clear case ownership.
- Enables structured case resolution and reopening.
- Synchronizes supported dashboard actions with CRM records.

---

## 11. Standardized Data Exchange

The workflows exchange structured JSON information to maintain consistent processing across communication channels and operational components.

### Representative Message Fields

| Field | Purpose |
| --- | --- |
| customer_id | Identifies the customer record |
| customer_name | Represents the available customer name |
| customer_email | Supports email identification and delivery |
| customer_phone | Supports phone identification and WhatsApp delivery |
| channel | Identifies the communication channel |
| message_id | Identifies an individual customer interaction |
| session_id | Supports conversation session context |
| message | Contains incoming customer message content |
| timestamp | Represents message timing information |

### Representative AI Understanding Fields

| Field | Purpose |
| --- | --- |
| intent | Customer message classification |
| urgency | Urgency assessment |
| sentiment | Customer sentiment assessment |
| suggested_response | Proposed customer response |
| requires_human | Indicates human intervention requirements |
| escalation_type | Represents the applicable escalation classification |
| required_handling | Describes the required handling approach |

Field names and data structures may vary between workflow stages.

The exported workflow mappings should be treated as the authoritative reference for exact integration payloads.

---

## 12. Centralized CRM Integration

Google Sheets provides the centralized data layer for the functional prototype.

| Sheet | Primary Usage |
| --- | --- |
| Customers | Customer identification and profile management |
| Conversations | Interaction history, AI understanding, and delivery information |
| Escalations | Human support case management |
| Knowledge Base | Business reference information for AI processing |

The workflows use customer and message identifiers to associate relevant records.

Google Sheets does not provide the transactional integrity or enforced relational constraints of a dedicated relational database.

---

## 13. Workflow Validation and Business Rules

The system incorporates workflow-level controls to support consistent customer processing.

| Control | Operational Purpose |
| --- | --- |
| Incoming message validation | Prevents unsupported WhatsApp events from entering normal processing |
| Customer identifier matching | Supports existing customer recognition |
| Message identifiers | Supports conversation-level record management |
| AI output validation | Reduces downstream processing of unsupported AI output |
| Existing escalation checks | Helps prevent unnecessary automated handling and duplicate cases |
| Response eligibility checks | Determines whether a response should be delivered |
| Contact information validation | Reduces unsupported email and WhatsApp delivery attempts |
| Dashboard request validation | Supports controlled escalation management |
| Reopening eligibility checks | Supports appropriate reopening of resolved cases |

These controls provide workflow-level safeguards but do not represent comprehensive production security or reliability guarantees.

---

## 14. Representative End-to-End Scenarios

### Scenario A — Routine Course Inquiry

1. A customer submits a course inquiry.
2. The message enters through a supported communication channel.
3. The central CRM identifies or creates the customer record.
4. The conversation is recorded.
5. The AI engine retrieves available context and knowledge.
6. A structured response is generated and validated.
7. An eligible response is returned or delivered through the applicable channel.
8. Relevant processing information is recorded in the CRM.

### Scenario B — Billing Issue Requiring Human Intervention

1. A customer reports a duplicate payment.
2. The incoming message is normalized and recorded.
3. The AI engine classifies the issue as requiring human intervention.
4. The Escalation Handler evaluates existing escalation information.
5. An escalation record is created or updated where applicable.
6. The support team receives an internal notification.
7. A human agent reviews the case through the dashboard.

### Scenario C — Cross-Channel Customer Continuity

1. A customer initially communicates through website live chat.
2. The interaction is associated with a centralized customer record.
3. The customer later communicates through another supported channel.
4. The workflow attempts to match available customer identifiers.
5. Relevant conversation history is retrieved.
6. The AI engine uses available customer context to support its response.

Cross-channel recognition depends on consistent customer identification information.

### Scenario D — Human Support Case Management

1. An escalated issue appears in the human support dashboard.
2. A support agent is assigned to the case.
3. The case status is updated to in progress.
4. The agent investigates the customer issue.
5. Resolution notes are recorded.
6. The case is marked as resolved.
7. If further attention is required, the case can be reopened with a documented reason.

---

## 15. Workflow Configuration Requirements

The public workflow exports have been sanitized for portfolio demonstration and technical review.

Before importing and activating the workflows, configure the following:

- Gmail credentials and email label information.
- OpenAI authentication.
- Google Sheets credentials and spreadsheet identifiers.
- WhatsApp API configuration.
- Incoming and internal webhook endpoints.
- Human Support Dashboard API authentication.
- Lovable frontend integration settings.
- Internal support notification destinations.

Webhook paths and internal endpoint placeholders must be reconciled across connected workflows.

The exported files are not intended to operate immediately without environment-specific configuration.

---

## 16. Troubleshooting Guide

| Observed Issue | Recommended Investigation |
| --- | --- |
| Incoming email does not trigger processing | Check Gmail credentials, label filters, polling configuration, and message eligibility |
| WhatsApp execution stops after validation | Inspect message type, group status, sender identity, and message content |
| Customer record is not matched | Review email and phone normalization and existing CRM records |
| Conversation record is not updated | Check message identifiers, spreadsheet mappings, and node execution output |
| AI response is missing or invalid | Review OpenAI authentication, prompt context, API output, and parsing logic |
| Unexpected duplicate escalation | Inspect existing escalation lookup and record matching logic |
| Escalation notification is not received | Review escalation routing, Gmail credentials, and notification configuration |
| Customer response is not delivered | Check delivery eligibility, channel routing, contact information, and provider response |
| Dashboard request fails | Check webhook configuration, authentication, action parameters, and escalation identifier |
| Dashboard and CRM records differ | Review spreadsheet mappings, API responses, and record update execution |

Troubleshooting should begin with the relevant n8n execution record and the output of the last successfully executed node.

---

## 17. Testing and Validation Scope

The original implementation was evaluated through controlled functional testing.

Testing covered:

- Email intake.
- WhatsApp intake.
- Website live chat.
- Customer identification.
- CRM record creation and updates.
- Conversation history retrieval.
- AI-generated customer responses.
- Human escalation classification.
- Escalation notifications.
- Agent assignment.
- Escalation status updates.
- Case resolution.
- Case reopening.
- Dashboard and CRM synchronization.

The sanitized public workflow exports have not been independently executed as a complete deployment package.

Successful controlled testing does not establish production-scale reliability, security certification, or guaranteed service availability.

---

## 18. Operational Limitations and Future Improvements

The current implementation is a functional prototype.

Potential improvements include:

- Stronger webhook authentication.
- Comprehensive idempotency controls.
- Improved customer identity resolution.
- Persistent message queues.
- Automated retry and timeout policies.
- Centralized execution monitoring.
- Structured operational analytics.
- Role-based dashboard authorization.
- Automated regression testing.
- Migration to a scalable relational database.
- Improved AI response evaluation.
- Comprehensive security and privacy controls.

---

## 19. Conclusion

The NovaMind Academy workflow architecture demonstrates how modular automation can integrate customer communication, CRM management, AI understanding, response delivery, and human support operations.

The seven workflows collectively demonstrate practical implementation capabilities in:

- n8n workflow automation.
- API and webhook integration.
- Customer data normalization.
- CRM design and management.
- AI-powered customer understanding.
- Conditional routing and business logic.
- Human-in-the-loop automation.
- Customer support operations.
- Technical documentation.

The system provides a functional foundation for exploring intelligent customer support automation while maintaining human oversight for issues requiring additional attention.

---

## Project Information

**Project:** NovaMind Academy

**Developer:** Olubunmi Akinola

**Professional Focus:** Operations, CRM & AI Workflow Automation | Customer Success & Support Systems

**Program:** BigBrain n8n Internship Program

---

[Return to Project README](../README.md)

[View System Architecture](system-architecture.md)
