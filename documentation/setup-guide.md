# NovaMind Academy — System Setup and Configuration Guide

## 1. Introduction

This document provides setup, configuration, integration, and validation guidance for the NovaMind Academy AI-Powered Multi-Channel Customer Support & Human Escalation System.

The system combines workflow automation, artificial intelligence, centralized customer relationship management, multi-channel communication, and human-led support operations.

It was developed as part of the BigBrain n8n Internship Program to demonstrate the practical application of AI and automation in customer support and business operations.

### Purpose of This Guide

This guide is intended to help developers, automation specialists, technical reviewers, and other interested professionals understand how to:

- Import and configure the n8n workflows.
- Establish the centralized CRM environment.
- Configure external service integrations.
- Connect customer communication channels.
- Configure AI-powered customer understanding.
- Enable human escalation management.
- Connect the customer-facing website and support dashboard.
- Perform controlled end-to-end system testing.

> The repository contains sanitized workflow exports. Environment-specific configuration, credentials, endpoints, and service connections must be supplied before execution.

---

## 2. Related Documentation

| Document | Description |
|---|---|
| [Project README](../README.md) | Project overview, capabilities, business value, and validation summary |
| [System Architecture](system-architecture.md) | Architectural design, system components, and integration relationships |
| [Workflow Guide](workflow-guide.md) | Detailed explanation of the seven n8n workflows |
| [Workflow Exports](../workflows/) | Sanitized n8n workflow JSON files |

---

## 3. System Prerequisites

### 3.1 Required Platforms and Services

| Platform | Purpose | Requirement |
|---|---|---|
| n8n | Workflow automation and orchestration | Required |
| Google Sheets | Centralized CRM and knowledge base | Required |
| OpenAI | AI understanding and response generation | Required |
| Gmail | Email intake, response delivery, and support notifications | Required for email functionality |
| WhatsApp API provider | WhatsApp message intake and delivery | Required for WhatsApp functionality |
| Lovable or equivalent frontend | Customer-facing website and support dashboard | Required for frontend functionality |
| HTTPS-enabled endpoints | Communication between workflows and external services | Required for externally accessible integrations |

The original implementation uses WSAPI for WhatsApp connectivity and Lovable for the customer-facing website and human support dashboard.

Alternative providers may be used, but their authentication methods, request formats, and response structures may require workflow modifications.

### 3.2 Required Access

Before beginning configuration, ensure access to:

- An n8n environment that supports the exported workflow nodes.
- A Google account with permission to create and manage spreadsheets.
- A Gmail account suitable for controlled support testing.
- An OpenAI API account with access to a compatible model.
- A configured WhatsApp API account, where applicable.
- A frontend development environment.
- Permission to configure credentials and webhook integrations.

### 3.3 Recommended Setup Environment

Use a dedicated development or testing environment before connecting live customer communication channels.

Recommended practices include:

- Separate test and production credentials.
- Dedicated test email accounts.
- Authorized WhatsApp test contacts.
- Synthetic customer records.
- Restricted access to administrative interfaces.
- Secure storage of API credentials.
- Controlled workflow activation.

---

## 4. Setup Overview

The following diagram illustrates the recommended configuration process.

```mermaid
flowchart TD
    A["Prepare Test Environment"] --> B["Import n8n Workflows"]
    B --> C["Create Google Sheets CRM"]
    C --> D["Configure Credentials"]
    D --> E["Configure Internal Endpoints"]
    E --> F["Configure AI Engine"]
    F --> G["Connect Communication Channels"]
    G --> H["Connect Website and Dashboard"]
    H --> I["Activate Dependencies"]
    I --> J["Run Controlled Tests"]
    J --> K{"Validation Successful?"}
    K -->|No| L["Review and Troubleshoot"]
    L --> I
    K -->|Yes| M["Validated Prototype"]
```

The setup process is dependency-based. Importing the workflow files alone does not establish a fully operational system.

---

## 5. Obtain the Workflow Files

The repository includes seven modular n8n workflow exports.

| No. | Workflow File | Responsibility |
|---|---|---|
| 01 | [Email Intake](../workflows/01-email-intake.json) | Receives and normalizes customer emails |
| 02 | [WhatsApp Intake](../workflows/02-whatsapp-intake.json) | Receives and validates WhatsApp messages |
| 03 | [Central Customer Identification and CRM](../workflows/03-central-customer-identification-crm.json) | Identifies customers, records conversations, and coordinates processing |
| 04 | [AI Understanding Engine](../workflows/04-ai-understanding-engine.json) | Retrieves context, classifies messages, and determines response requirements |
| 05 | [Escalation Handler](../workflows/05-escalation-handler.json) | Manages escalation records and internal notifications |
| 06 | [Response Delivery Router](../workflows/06-response-delivery-router.json) | Delivers eligible responses through supported channels |
| 07 | [Human Support Dashboard API](../workflows/07-human-support-dashboard-api.json) | Supports human-led escalation case management |

Download the workflow JSON files individually or obtain a local copy of the repository.

The numerical naming convention reflects logical workflow organization rather than a mandatory execution or activation sequence.

---

## 6. Import the Workflows into n8n

### 6.1 Import Procedure

For each workflow:

1. Sign in to the n8n environment.
2. Create or open a workflow.
3. Locate the workflow import option.
4. Select the option to import from a file.
5. Choose the corresponding JSON file.
6. Review the imported nodes and connections.
7. Save the workflow.
8. Keep the workflow inactive until configuration is complete.

Repeat this process for all seven workflow files.

The exact import controls may vary depending on the installed n8n version.

### 6.2 Post-Import Review

After importing each workflow, inspect:

- Node availability and compatibility.
- Workflow connections.
- Code node expressions.
- HTTP Request configurations.
- Webhook configurations.
- Google Sheets resource selections.
- Gmail operations.
- OpenAI model configuration.
- Conditional routing.
- Response formatting.
- Missing credential references.

### 6.3 Sanitized Export Considerations

The public workflow exports have been prepared for portfolio demonstration and technical review.

Private environment-specific values have been removed or replaced with placeholders where applicable.

Examples of configuration requiring replacement include:

- Credential references.
- Spreadsheet identifiers.
- Gmail label identifiers.
- Internal webhook URLs.
- External API endpoints.
- Authentication values.
- Environment-specific integration settings.

Do not activate imported workflows before completing the required configuration.

---

## 7. Configure the Centralized Google Sheets CRM

### 7.1 Create the CRM Spreadsheet

Create a Google Sheets document using a descriptive name, such as:

**Multi-Channel AI CRM – NovaMind Academy**

The spreadsheet serves as the centralized data layer for the functional prototype.

### 7.2 Create the Required Worksheets

Create the following primary worksheets:

| Worksheet | Responsibility |
|---|---|
| Customers | Customer identity and contact information |
| Conversations | Customer messages, AI understanding, and response information |
| Escalations | Human support cases and case management information |
| Knowledge Base | Reference information used during AI understanding |

An additional backup worksheet may be maintained for controlled administrative purposes.

The primary worksheets must be available before configuring the Google Sheets nodes.

### 7.3 Logical Data Relationships

```mermaid
flowchart LR
    A["Customers"] -->|Customer ID| B["Conversations"]
    A -->|Customer ID| C["Escalations"]
    B -->|Message Context| C
    B -->|History| D["AI Engine"]
    E["Knowledge Base"] -->|Reference Information| D
    D -->|Understanding Results| B
    F["Support Dashboard"] <-->|Case Management| C
```

Customer identifiers and message identifiers support logical relationships between records.

Google Sheets does not enforce relational database constraints. Record consistency therefore depends on workflow validation, matching logic, and accurate field management.

### 7.4 Customers Worksheet

The Customers worksheet stores information required for customer identification and support continuity.

Its logical data categories include:

- Customer identifier.
- Customer name.
- Email address.
- Phone number.
- Customer status.
- Communication channel information.
- Interaction timestamps.
- Interaction counts.
- Relevant customer notes.

### 7.5 Conversations Worksheet

The Conversations worksheet stores customer communication and processing information.

Its logical data categories include:

- Message identifier.
- Customer identifier.
- Session identifier.
- Communication channel.
- Incoming customer message.
- Message timestamp.
- Customer intent.
- Urgency.
- Sentiment.
- AI-generated response.
- Response status.
- Handling responsibility.
- Context usage.
- Escalation information.
- Delivery information.

Examples of field names used within the implementation include:

- `Message_ID`
- `Intent`
- `AI_Response`
- `Response_Status`
- `Handled_By`
- `Context_Used`
- `Escalation_Flag`

### 7.6 Escalations Worksheet

The Escalations worksheet supports human-led customer support operations.

Its logical data categories include:

- Escalation identifier.
- Customer identifier.
- Related message information.
- Escalation reason.
- Escalation type.
- Urgency or priority.
- Case status.
- Assigned support agent.
- Case creation information.
- Resolution notes.
- Resolution timestamp.
- Reopening reason.

### 7.7 Knowledge Base Worksheet

The Knowledge Base worksheet stores approved reference information used by the AI Understanding Engine.

Its content may include:

- Course information.
- Pricing.
- Course duration.
- Enrollment information.
- Frequently asked questions.
- Refund policies.
- Support availability.
- Business policies.
- Escalation guidance.

### 7.8 Important Field Mapping Requirement

The data categories above describe the logical CRM structure.

They are not a complete, exact worksheet header specification.

Before running the workflows:

1. Inspect the Google Sheets nodes in the imported workflows.
2. Identify the exact worksheet names and column mappings.
3. Create the corresponding worksheet headers.
4. Preserve the required spelling, capitalization, and formatting.
5. Configure the correct matching columns.
6. Refresh the available fields where necessary.
7. Verify that update operations target the intended records.

Do not substitute descriptive field names for the actual column names expected by the workflow.

### 7.9 Configure Spreadsheet References

For every Google Sheets node:

1. Select the appropriate Google Sheets credential.
2. Select the newly created CRM spreadsheet.
3. Select the correct worksheet.
4. Review the configured operation.
5. Confirm the field mappings.
6. Confirm the matching column for lookup and update operations.
7. Save the configuration.

Spreadsheet placeholders must be replaced consistently across all applicable workflows.

---

## 8. Configure Credentials and External Services

Credentials must be created within the deployment environment rather than stored directly in the public workflow files.

### 8.1 Credential Overview

| Integration | Configuration Required |
|---|---|
| Google Sheets | Authorized spreadsheet access |
| Gmail | Authorized mailbox access |
| OpenAI | Valid API credentials and compatible model access |
| WhatsApp API | Provider-specific authentication and account configuration |
| Internal webhooks | Appropriate authentication and endpoint configuration |
| Dashboard API | Secure administrative access controls |

### 8.2 Google Sheets Credentials

Within n8n:

1. Open the credentials section.
2. Create or select a supported Google Sheets credential.
3. Complete the required authorization process.
4. Confirm access to the CRM spreadsheet.
5. Assign the credential to all relevant Google Sheets nodes.
6. Test a controlled read operation.
7. Test a controlled write operation using synthetic data.

Use the minimum permissions necessary for the intended operations.

### 8.3 Gmail Credentials

Create or select a Gmail credential and authorize the appropriate test mailbox.

The Gmail integration supports:

- Incoming customer email detection.
- Eligible customer email responses.
- Internal escalation notifications.

Configure the relevant Gmail nodes in:

- Workflow 01 — Email Intake.
- Workflow 05 — Escalation Handler.
- Workflow 06 — Response Delivery Router.

Review recipient fields, sender configuration, mailbox filters, and notification settings before activation.

### 8.4 OpenAI Credentials

Within n8n:

1. Create or select an OpenAI credential.
2. Supply a valid API key through the credential configuration.
3. Open Workflow 04 — AI Understanding Engine.
4. Assign the credential to the applicable OpenAI node.
5. Confirm that the configured model is available.
6. Review the AI instructions and expected output structure.
7. Perform a controlled test request.

Model availability, pricing, and supported capabilities may vary by account and deployment environment.

### 8.5 WhatsApp API Credentials

Configure the WhatsApp provider account according to the provider's requirements.

Review:

- Account or instance configuration.
- API endpoint.
- Authentication method.
- Incoming webhook configuration.
- Message event structure.
- Recipient phone number format.
- Outgoing message request structure.

The original implementation uses WSAPI.

A different WhatsApp provider may require changes to the message normalization and delivery nodes.

### 8.6 Credential Security

Never include the following in a public repository:

- API keys.
- Access tokens.
- Refresh tokens.
- Passwords.
- Authorization header values.
- Private credential configuration.
- Personal mailbox information.
- Live administrative secrets.

Use n8n credentials or an appropriate secure secret-management mechanism.

---

## 9. Configure Internal Workflow Communication

### 9.1 Webhook-Based Integration

The system uses webhook-based communication between applicable workflows and external interfaces.

Internal workflow communication must be configured using endpoints belonging to the new deployment environment.

### 9.2 Endpoint Mapping

| Source | Destination | Purpose |
|---|---|---|
| Email Intake | Central CRM | Forward normalized email messages |
| WhatsApp Intake | Central CRM | Forward validated WhatsApp messages |
| Website Chat | Central CRM | Submit website customer messages |
| Central CRM | AI Understanding Engine | Request customer understanding |
| AI Understanding Engine | Escalation Handler | Trigger eligible human escalation |
| Central CRM | Response Delivery Router | Deliver eligible response packages |
| Support Dashboard | Dashboard API | Retrieve and manage escalation cases |
| WhatsApp Provider | WhatsApp Intake | Deliver incoming WhatsApp events |

### 9.3 Endpoint Configuration Process

For each webhook-based destination:

1. Open the destination workflow.
2. Locate its receiving Webhook node.
3. Review the HTTP method.
4. Configure a suitable webhook path.
5. Review the authentication requirements.
6. Obtain the appropriate test or production webhook URL.
7. Open the corresponding source workflow.
8. Locate the HTTP Request node that calls the destination.
9. Replace the sanitized endpoint with the configured URL.
10. Confirm the HTTP method, headers, and request body.
11. Test the connection.

Repeat this process for all applicable workflow dependencies.

### 9.4 Example Endpoint Convention

The following URLs are illustrative examples only.

| Service | Example Endpoint |
|---|---|
| Central CRM | `https://your-n8n.example.com/webhook/customer-lookup` |
| AI Engine | `https://your-n8n.example.com/webhook/ai-engine` |
| Escalation Handler | `https://your-n8n.example.com/webhook/escalation-handler` |
| Response Delivery | `https://your-n8n.example.com/webhook/response-delivery` |
| WhatsApp Intake | `https://your-n8n.example.com/webhook/whatsapp-intake` |
| Dashboard API | `https://your-n8n.example.com/webhook/dashboard-api` |

These examples are not active service endpoints.

The actual webhook paths must match the paths configured in the receiving workflows.

Different sanitized exports may contain different placeholder naming conventions. Replace them consistently so that every source points to the correct destination.

### 9.5 Test and Production URLs

n8n provides webhook URLs for different execution contexts.

During configuration:

- Use test webhook URLs when manually listening for test events.
- Use production webhook URLs when the receiving workflow is active or published.
- Do not assume that a test URL remains available outside its listening session.
- Ensure that internal HTTP Request nodes use the appropriate destination URL.
- Confirm that receiving workflows are available before testing upstream workflows.

### 9.6 Endpoint Security

Webhook paths alone do not provide sufficient access protection.

Before exposing endpoints externally, configure appropriate authentication, request validation, access restrictions, and monitoring.

---

## 10. Configure the AI Understanding Engine

Workflow 04 provides structured AI-powered customer understanding.

### 10.1 AI Processing Responsibilities

The AI Understanding Engine is designed to:

- Retrieve available customer context.
- Retrieve relevant conversation history.
- Evaluate existing escalation information.
- Retrieve approved knowledge base content.
- Interpret the incoming customer message.
- Identify customer intent.
- Assess urgency and sentiment.
- Determine whether human intervention is required.
- Generate an appropriate suggested response.
- Validate and record structured understanding results.

### 10.2 Knowledge Base Configuration

Populate the Knowledge Base worksheet with approved business information.

The following fictional course catalog was used within the NovaMind Academy demonstration environment.

| Course or Service | Example Price | Duration |
|---|---:|---|
| AI Fundamentals Course | $97 | 6 hours |
| Make.com Automation Masterclass | $147 | 8 hours |
| n8n Agent Builder Bootcamp | $197 | 10 hours |
| GoHighLevel CRM Certification | $127 | 7 hours |
| Business Operations Blueprint | $247 | 9 hours |
| Monthly Mentorship Community | $49/month | Subscription |

Example demonstration policies include:

- A 14-day money-back guarantee.
- Support availability from Monday to Friday.
- Support hours of 8:00 AM to 6:00 PM WAT.

These values are fictional demonstration content and should not be interpreted as current commercial offerings.

Review both the knowledge base and any reference information embedded within the AI instructions to prevent conflicting business information.

### 10.3 AI Output Requirements

The implementation uses structured AI understanding information.

Examples of expected output fields include:

| Field | Purpose |
|---|---|
| `intent` | Identifies the customer's primary request |
| `urgency` | Represents the assessed urgency |
| `sentiment` | Represents the assessed customer sentiment |
| `required_handling` | Describes the expected handling approach |
| `requires_human` | Indicates whether human intervention is required |
| `escalation_type` | Describes the applicable escalation classification |
| `suggested_response` | Contains the proposed customer response |

Review the actual prompt, parsing logic, and validation rules before changing field names or permitted values.

### 10.4 AI Decision Process

```mermaid
flowchart TD
    A["Customer Message and Context"] --> B["Conversation History"]
    B --> C["Existing Escalation Check"]
    C --> D{"Block Normal AI Handling?"}
    D -->|Yes| E["Controlled Outcome"]
    D -->|No| F["Retrieve Knowledge"]
    F --> G["AI Understanding"]
    G --> H["Validate Output"]
    H --> I{"Human Review Required?"}
    I -->|Yes| J["Escalation Handler"]
    I -->|No| K["Eligible AI Response"]
```

The diagram summarizes the primary decision process.

Supported invalid-output conditions are handled through workflow validation and fallback logic.

Comprehensive protection against incorrect AI responses, prompt injection, infrastructure failures, and external API errors requires additional production safeguards.

---

## 11. Configure Customer Communication Channels

### 11.1 Email Channel

Open Workflow 01 — Email Intake.

Configure:

- Gmail trigger credentials.
- Mailbox or label filters.
- Trigger polling settings.
- Message extraction and normalization.
- Central CRM endpoint.

Replace any sanitized Gmail label identifier with the identifier appropriate to the configured mailbox.

Use a dedicated test mailbox or label to avoid processing unrelated personal messages.

#### Email Validation

Send a controlled test email and verify that:

- The Gmail trigger detects the message.
- Sender information is extracted.
- Message content is normalized.
- A message identifier is generated.
- The normalized message reaches the Central CRM.
- The conversation is recorded.
- The appropriate response or escalation route is selected.

### 11.2 WhatsApp Channel

Open Workflow 02 — WhatsApp Intake.

Configure:

- Incoming webhook path.
- Webhook authentication or provider verification.
- Provider event subscription.
- Message validation rules.
- Central CRM endpoint.

The original workflow validates supported incoming text messages and excludes applicable group messages and messages sent by the connected account itself.

#### WhatsApp Validation

Using an authorized test contact:

1. Send a supported text message.
2. Confirm receipt by the webhook.
3. Review the message validation result.
4. Confirm normalized sender and message information.
5. Verify that the Central CRM receives the message.
6. Confirm the appropriate processing outcome.
7. Verify eligible WhatsApp response delivery.

Avoid connecting uncontrolled live traffic during initial testing.

### 11.3 Website Live Chat

The website live chat connects directly to the Central Customer Identification and CRM workflow.

A separate website chat intake workflow is not required by the original implementation.

The frontend must provide the message and customer information expected by the receiving workflow.

Logical request information includes:

- Communication channel.
- Customer name.
- Email address, where available.
- Phone number, where available.
- Customer message.
- Session information.
- Message identification information.
- Timestamp information.

The exact request structure must be verified against the receiving workflow.

#### Website Chat Validation

Confirm that:

- The chat interface submits a valid request.
- The Central CRM receives the message.
- Customer identification is performed.
- Conversation information is recorded.
- The AI Understanding Engine processes the request.
- The frontend displays the applicable response or acknowledgment.

---

## 12. Configure the Response Delivery Router

Workflow 06 manages eligible customer response delivery.

### 12.1 Supported Delivery Routes

| Channel | Delivery Mechanism |
|---|---|
| Website Chat | Structured response for frontend handling |
| Email | Gmail integration |
| WhatsApp | Configured WhatsApp API |
| Unsupported Channel | Applicable validation or error outcome |

### 12.2 Configuration Requirements

Review and configure:

- Receiving webhook.
- Response package validation.
- Channel routing conditions.
- Email recipient validation.
- Phone number validation.
- Gmail credentials.
- WhatsApp API authentication.
- WhatsApp message formatting.
- Google Sheets delivery logging.
- Route-specific response formatting.

### 12.3 Response Eligibility

Not every processed customer message should produce an automated customer response.

The system evaluates applicable conditions such as:

- Response availability.
- Supported communication channel.
- Handling status.
- Escalation requirements.
- Existing escalation context.
- Recipient information.

Messages requiring human intervention may follow a different acknowledgment or handling route.

### 12.4 Delivery Validation

Test each supported channel independently.

Verify that:

- Eligible responses reach the intended channel.
- Invalid response packages are blocked appropriately.
- Delivery information is recorded where supported.
- Human escalation conditions do not produce unintended routine responses.
- Unsupported channels receive the applicable error or validation outcome.

---

## 13. Configure Human Escalation Management

Workflow 05 manages customer issues requiring human intervention.

### 13.1 Configuration Requirements

Configure the following components:

- Receiving webhook.
- Escalation request validation.
- Existing escalation lookup.
- Escalation record creation or update.
- Customer and conversation references.
- Internal Gmail notification.
- Escalation response formatting.

Replace demonstration notification recipients with authorized support team addresses.

### 13.2 Example Escalation Scenarios

| Customer Scenario | Expected Handling |
|---|---|
| Routine course inquiry | Eligible automated response |
| Duplicate payment complaint | Human escalation |
| Refund request | Human review |
| Urgent course access issue | Human escalation where required |
| Existing unresolved support case | Applicable controlled handling |
| Insufficient approved information | Human review where required |

The actual handling outcome depends on the AI instructions, workflow validation, and applicable business rules.

### 13.3 Escalation Validation

Submit a controlled billing or account-access scenario.

Confirm that:

- Human intervention is identified.
- The escalation handler receives the request.
- An applicable escalation record is created or updated.
- Customer and message references are retained.
- Internal support notification is generated.
- The conversation record reflects the appropriate handling status.
- The escalation is available for human support management.

---

## 14. Configure the Human Support Dashboard API

Workflow 07 provides the backend interface for human-led escalation management.

### 14.1 Supported Dashboard Operations

| Operation | Responsibility |
|---|---|
| Retrieve Escalations | Retrieve available escalation records |
| Retrieve Individual Case | Retrieve information for a specific escalation |
| Assign or Reassign Agent | Update the responsible support agent |
| Update Status | Update the case handling status |
| Resolve Escalation | Record resolution information |
| Reopen Escalation | Reopen an eligible resolved case with a reason |

### 14.2 API Configuration

Open Workflow 07 and review:

- Receiving webhook.
- Request validation.
- Supported action routing.
- Google Sheets credentials.
- Escalation record matching.
- Agent assignment logic.
- Status update logic.
- Resolution processing.
- Reopening validation.
- API response formatting.

The frontend request format must match the action names and required fields implemented in the workflow.

Do not assume that the descriptive operation names in this guide are the literal API action values.

### 14.3 Escalation Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress: Agent begins handling
    InProgress --> Resolved: Resolution recorded
    Open --> Resolved: Case resolved
    Resolved --> Open: Reopened with reason
```

Agent assignment and reassignment are separate case management operations.

The original implementation supports recording resolution notes and reopening reasons.

### 14.4 Dashboard Validation

Using a synthetic escalation record:

1. Retrieve the escalation list.
2. Open an individual escalation.
3. Assign a support agent.
4. Update the case to in progress.
5. Resolve the case with appropriate notes.
6. Reopen the resolved case with a documented reason.
7. Verify the corresponding CRM updates.

Confirm that the dashboard and CRM display consistent information after each supported operation.

---

## 15. Configure the Lovable Frontend

The original implementation uses Lovable to provide customer-facing and administrative interfaces.

### 15.1 Customer-Facing Interface

The customer-facing website supports:

- Course and service presentation.
- Customer support access.
- Website live chat.
- Submission of customer inquiries.
- Display of applicable responses.

Connect the chat interface to the configured Central CRM endpoint using the request and response structure expected by the workflow.

### 15.2 Human Support Interface

The administrative dashboard supports:

- Escalation visibility.
- Individual case review.
- Agent assignment and reassignment.
- Case status management.
- Resolution documentation.
- Reopening management.

Connect the administrative interface to the configured Dashboard API.

### 15.3 Frontend Integration Architecture

```mermaid
flowchart LR
    A["Customer"] --> B["Website Chat"]
    B <-->|Message and Response| C["Central CRM"]
    C --> D["AI Engine"]
    D --> E["Escalation Handler"]
    E --> F["Escalation Records"]
    G["Support Agent"] --> H["Support Dashboard"]
    H <-->|Case Management| I["Dashboard API"]
    I <-->|Read and Update| F
```

### 15.4 Frontend Security Requirements

Administrative functionality must not be exposed as unrestricted public functionality.

Recommended controls include:

- User authentication.
- Role-based authorization.
- Server-side access validation.
- Protected API requests.
- Restricted administrative routes.
- Appropriate cross-origin configuration.
- Request rate limiting.
- Secure secret management.

Do not embed privileged credentials in browser-accessible frontend code.

Where necessary, use a protected server-side integration layer between the frontend and administrative workflows.

### 15.5 Frontend Availability

The workflow exports provide the automation backend.

They do not, by themselves, recreate the original Lovable website or administrative dashboard.

A compatible frontend must be configured separately using the relevant workflow request and response contracts.

---

## 16. Recommended Workflow Activation Sequence

Workflow activation should follow integration dependencies rather than numerical filename order.

### 16.1 Activation Order

| Order | Workflow | Reason |
|---|---|---|
| 1 | 05 — Escalation Handler | Makes human escalation processing available |
| 2 | 06 — Response Delivery Router | Makes eligible response delivery available |
| 3 | 04 — AI Understanding Engine | Enables AI processing and escalation decisions |
| 4 | 03 — Central Customer Identification and CRM | Enables centralized customer processing |
| 5 | 07 — Human Support Dashboard API | Enables controlled human case management |
| 6 | 01 — Email Intake | Enables incoming email processing |
| 7 | 02 — WhatsApp Intake | Enables incoming WhatsApp processing |

Connect and test the website chat after the required backend dependencies are available.

The Dashboard API can be configured and validated independently once its CRM dependencies are ready.

### 16.2 Activation Dependency Diagram

```mermaid
flowchart TD
    A["CRM and Credentials Ready"] --> B["05 Escalation Handler"]
    A --> C["06 Delivery Router"]
    B --> D["04 AI Engine"]
    D --> E["03 Central CRM"]
    C --> E
    A --> F["07 Dashboard API"]
    E --> G["01 Email Intake"]
    E --> H["02 WhatsApp Intake"]
    E --> I["Website Chat"]
    F --> J["Support Dashboard"]
```

### 16.3 Before Activation

Confirm that:

- Required credentials are assigned.
- Spreadsheet references are correct.
- Worksheet mappings are complete.
- Internal webhook URLs are configured.
- Notification recipients are authorized.
- External API settings are valid.
- Appropriate access controls are configured.
- Test data is available.
- Live customer traffic is restricted during validation.

Depending on the n8n version, workflow activation may be presented as publishing or enabling the workflow.

---

## 17. End-to-End System Validation

Perform controlled testing after completing the required configuration.

The following scenarios provide a recommended validation plan.

They are not evidence that a newly configured deployment has already passed testing.

### 17.1 Test Scenario 01 — Routine Email Inquiry

**Example message:**

> Hello NovaMind Support, I would like to know the price and duration of the AI Fundamentals Course.

**Expected outcomes:**

- Email trigger detects the message.
- Customer information is normalized.
- Customer record is identified or created.
- Conversation is recorded.
- AI understanding retrieves relevant information.
- An eligible customer response is generated.
- Applicable email delivery information is recorded.

### 17.2 Test Scenario 02 — Website Chat Inquiry

**Example message:**

> Hi, I am interested in learning automation. Which course would you recommend for a beginner?

**Expected outcomes:**

- Website chat submits the message.
- Central CRM identifies or creates the customer.
- Conversation information is recorded.
- AI understanding uses approved knowledge.
- An applicable response is returned to the chat interface.

### 17.3 Test Scenario 03 — WhatsApp Inquiry

**Example message:**

> Hello, how long does the n8n Agent Builder Bootcamp take to complete?

**Expected outcomes:**

- WhatsApp webhook receives the message.
- Incoming message validation succeeds.
- Message information is normalized.
- Central CRM processes the customer information.
- An eligible response is delivered through WhatsApp.

### 17.4 Test Scenario 04 — Cross-Channel Customer Continuity

Create an initial conversation through website chat using a synthetic customer identity.

Submit a subsequent message through another supported channel using an identifier associated with the same customer record.

**Expected outcomes:**

- The existing customer is identified where matching information is available.
- A duplicate customer record is not unnecessarily created.
- Relevant previous conversation information is retrieved.
- The new conversation is associated with the appropriate customer.
- The AI response reflects available relevant context.

Cross-channel continuity depends on matching identifiers or previously established identity information.

### 17.5 Test Scenario 05 — Billing Escalation

**Example message:**

> I was charged twice for the same course purchase. Please investigate and refund the duplicate payment.

**Expected outcomes:**

- The message is classified for human review.
- The escalation handler receives the applicable request.
- An escalation record is created or updated.
- An internal support notification is generated.
- The conversation reflects the appropriate escalation handling.
- The case becomes available in the support dashboard.

### 17.6 Test Scenario 06 — Existing Escalation Handling

Submit a follow-up message associated with an existing unresolved escalation.

**Expected outcomes:**

- Relevant escalation context is evaluated.
- Applicable normal AI handling is restricted.
- A controlled handling outcome is returned where appropriate.
- An unnecessary duplicate escalation is not created.

### 17.7 Test Scenario 07 — Human Support Lifecycle

Using an existing synthetic escalation:

1. Assign a support agent.
2. Update the case to in progress.
3. Resolve the case with notes.
4. Reopen the case with a documented reason.

**Expected outcomes:**

- Agent assignment is reflected in the CRM.
- Case status updates are recorded.
- Resolution information is retained.
- Reopening returns the eligible case to an open state.
- The previous resolved timestamp is cleared as applicable.
- Relevant historical assignment and resolution information is preserved.

### 17.8 Test Scenario 08 — Invalid Input

Submit an incomplete or unsupported request to an applicable workflow.

**Expected outcomes:**

- Supported validation rules identify the invalid request.
- Ineligible processing is blocked.
- An applicable validation or error outcome is returned.
- No unintended customer response is delivered.

### 17.9 Test Scenario 09 — Response Delivery Validation

Test eligible and ineligible response packages.

**Expected outcomes:**

- Eligible responses follow the appropriate channel route.
- Ineligible packages are blocked.
- Supported delivery outcomes are recorded.
- Invalid recipient information is handled according to the configured rules.

---

## 18. System Validation Checklist

Use this checklist to record the status of a newly configured environment.

### Environment Configuration

- [ ] All seven workflows imported.
- [ ] Required nodes available.
- [ ] Google Sheets CRM created.
- [ ] Required worksheets configured.
- [ ] Exact worksheet headers verified.
- [ ] Google Sheets credentials assigned.
- [ ] Gmail credentials assigned.
- [ ] OpenAI credentials assigned.
- [ ] WhatsApp API configured where applicable.
- [ ] Internal endpoints configured.
- [ ] Webhook authentication reviewed.
- [ ] Notification recipients verified.

### Customer Processing

- [ ] Email intake validated.
- [ ] WhatsApp intake validated.
- [ ] Website chat validated.
- [ ] New customer creation validated.
- [ ] Existing customer identification validated.
- [ ] Conversation logging validated.
- [ ] Cross-channel continuity validated.

### AI Processing

- [ ] Knowledge base retrieval validated.
- [ ] Conversation history retrieval validated.
- [ ] AI classification validated.
- [ ] Structured output validation reviewed.
- [ ] Routine response generation validated.
- [ ] Human escalation decisions validated.
- [ ] Existing escalation handling validated.

### Response Delivery

- [ ] Website response handling validated.
- [ ] Email response delivery validated.
- [ ] WhatsApp response delivery validated.
- [ ] Ineligible response blocking validated.
- [ ] Supported delivery logging validated.

### Human Support Operations

- [ ] Escalation creation validated.
- [ ] Internal notification validated.
- [ ] Dashboard case retrieval validated.
- [ ] Agent assignment validated.
- [ ] Agent reassignment validated.
- [ ] Status updates validated.
- [ ] Case resolution validated.
- [ ] Case reopening validated.
- [ ] Dashboard and CRM consistency validated.

### Security Review

- [ ] Credentials stored securely.
- [ ] Administrative access restricted.
- [ ] Public endpoints reviewed.
- [ ] Synthetic test data used.
- [ ] Sensitive information excluded from logs and public materials.
- [ ] Live traffic restricted until appropriate safeguards are established.

---

## 19. Troubleshooting Guide

### 19.1 Common Configuration Issues

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| Workflow cannot execute | Missing credentials or incompatible nodes | Review imported node configuration |
| Webhook returns not found | Incorrect path or unavailable receiving workflow | Verify endpoint and workflow activation |
| Gmail trigger does not execute | Incorrect mailbox, label, filter, or polling configuration | Review trigger settings and send a controlled test email |
| Google Sheets operation fails | Incorrect credential, spreadsheet, or worksheet | Reconnect the correct resource |
| Record update fails | Incorrect matching column or identifier | Verify record identifiers and update mappings |
| Customer is duplicated | Missing or inconsistent matching information | Review email and phone normalization |
| AI request fails | Invalid credentials, unavailable model, or API limitations | Review OpenAI configuration and execution details |
| AI output cannot be parsed | Unexpected output structure | Review prompt, parser, and validation rules |
| Escalation does not execute | Human intervention condition not satisfied or endpoint unavailable | Inspect decision output and escalation request |
| Duplicate escalation appears | Existing case matching or status logic issue | Review escalation lookup and validation |
| Email response is not delivered | Invalid recipient or Gmail configuration | Review delivery node execution |
| WhatsApp response is not delivered | Provider authentication or recipient format issue | Review API request and provider response |
| Dashboard cannot retrieve cases | Incorrect endpoint, request format, or authorization | Review dashboard integration and API execution |
| Dashboard update is not reflected in CRM | Incorrect case identifier or field mapping | Inspect the relevant update operation |

### 19.2 Recommended Troubleshooting Process

```mermaid
flowchart TD
    A["Identify Failed Scenario"] --> B["Open Workflow Execution"]
    B --> C["Locate First Failed Node"]
    C --> D["Inspect Input and Output"]
    D --> E["Review Configuration"]
    E --> F["Apply Controlled Correction"]
    F --> G["Repeat Test"]
    G --> H{"Expected Result?"}
    H -->|No| B
    H -->|Yes| I["Document Result"]
```

Troubleshoot the earliest failed dependency before changing downstream workflow logic.

Avoid modifying multiple unrelated nodes simultaneously, as this can make the original issue more difficult to isolate.

### 19.3 Execution Review

When reviewing n8n executions, inspect:

- Trigger input.
- Normalized message information.
- Customer lookup results.
- Record identifiers.
- Conditional branch outcomes.
- HTTP Request status and response.
- AI-generated structured output.
- Google Sheets operation results.
- Escalation decisions.
- Delivery results.

Avoid exposing credentials, personal customer information, or sensitive execution payloads in public screenshots.

---

## 20. Security and Privacy Considerations

The system processes customer communication and operational information.

A deployment should therefore consider both technical security and responsible data management.

### 20.1 Credential Management

- Store credentials securely.
- Restrict access to credential configuration.
- Avoid hardcoded secrets.
- Rotate compromised credentials.
- Separate testing and production credentials.

### 20.2 Customer Data Protection

- Collect only information necessary for support operations.
- Restrict access to customer records.
- Use synthetic data for demonstrations.
- Review execution data retention.
- Establish appropriate data retention and deletion policies.
- Avoid publishing customer contact information.

### 20.3 Webhook and API Protection

- Authenticate sensitive requests.
- Validate incoming payloads.
- Restrict administrative operations.
- Apply appropriate rate limits.
- Monitor unexpected request activity.
- Use HTTPS for external communication.

### 20.4 AI Safety and Reliability

- Use approved knowledge sources.
- Validate structured AI output.
- Maintain human review for sensitive cases.
- Avoid treating AI-generated content as automatically authoritative.
- Review prompt injection risks.
- Establish appropriate failure-handling procedures.

### 20.5 Human Support Controls

- Restrict dashboard access to authorized personnel.
- Validate permitted case management actions.
- Preserve relevant resolution information.
- Establish accountability for case ownership.
- Maintain appropriate operational audit records.

These are deployment recommendations and should not be interpreted as confirmation that every production security control is already implemented.

---

## 21. Deployment Limitations

NovaMind Academy is a functional portfolio prototype developed and evaluated through controlled testing.

The public repository is intended to demonstrate:

- Workflow architecture.
- AI-powered customer understanding.
- CRM integration.
- Multi-channel communication.
- Human escalation management.
- Operational process design.
- Technical documentation.

The sanitized exports require environment-specific configuration before execution.

Additional work may be necessary for:

- Exact CRM schema replication.
- Frontend recreation.
- Production-grade authentication.
- Comprehensive authorization.
- Advanced retry and recovery mechanisms.
- Transactional data integrity.
- Concurrent request handling.
- High-volume message processing.
- Monitoring and alerting.
- Comprehensive audit logging.
- AI evaluation and ongoing quality assurance.
- Regulatory and privacy compliance.

Google Sheets is suitable for demonstrating the centralized data model but may require replacement with a more robust database for larger or more demanding deployments.

The project does not claim independently measured production performance, guaranteed service availability, or production-scale reliability.

---

## 22. Operational Maintenance Recommendations

Following successful configuration, establish a maintenance process covering:

| Maintenance Area | Recommended Activity |
|---|---|
| Workflow Health | Review failed and unexpected executions |
| CRM Quality | Monitor missing fields, inconsistent identifiers, and duplicate records |
| Knowledge Base | Update approved business information |
| AI Quality | Review response accuracy and escalation decisions |
| Communication Channels | Verify integration availability and delivery outcomes |
| Human Support | Review open cases, ownership, and resolution information |
| Security | Review access permissions and credential management |
| Documentation | Update configuration and workflow documentation when changes occur |

The frequency of these activities should reflect the deployment environment and operational requirements.

---

## 23. Setup Completion Criteria

A configured prototype can be considered ready for controlled demonstration when:

- All required workflow dependencies are available.
- Customer communication channels operate as intended.
- Customer records are identified or created appropriately.
- Conversations are recorded consistently.
- AI understanding produces usable structured results.
- Eligible responses follow the appropriate delivery routes.
- Applicable human escalation scenarios are handled.
- Dashboard operations update the intended escalation records.
- Sensitive configuration remains protected.
- Controlled test outcomes are documented.

Successful demonstration does not automatically establish production readiness.

---

## 24. Conclusion

The NovaMind Academy system demonstrates how modular workflow automation, artificial intelligence, centralized CRM, multi-channel communication, and human support operations can be integrated into a coordinated customer support solution.

The setup process emphasizes:

- Structured configuration.
- Integration dependency management.
- Customer data consistency.
- Controlled AI decision-making.
- Human oversight.
- Operational visibility.
- Responsible deployment practices.

By separating workflow responsibilities and documenting configuration requirements, the project provides a foundation for technical review, controlled recreation, future improvement, and adaptation to other customer support environments.

---

## 25. Project Information

**Project:** NovaMind Academy — AI-Powered Multi-Channel Customer Support & Human Escalation System

**Developed by:** Olubunmi Akinola

**Professional Focus:** Operations, CRM & AI Workflow Automation Specialist | Customer Success & Support Systems

**Program:** BigBrain n8n Internship Program

**Project Type:** Functional AI and workflow automation portfolio project

---

[Return to Project README](../README.md) |
[System Architecture](system-architecture.md) |
[Workflow Guide](workflow-guide.md) |
[Workflow Exports](../workflows/)
