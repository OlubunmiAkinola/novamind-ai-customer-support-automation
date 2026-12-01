
# NovaMind Academy — CRM Data Model

## AI-Powered Multi-Channel Customer Support & Human Escalation System

**Document:** CRM Data Model  
**Project:** NovaMind Academy  
**Data Platform:** Google Sheets  
**Automation Platform:** n8n  
**Implementation Type:** Functional Prototype  

---

## 1. Introduction

The NovaMind Academy CRM serves as the centralized data foundation for the AI-powered multi-channel customer support and human escalation system.

It supports customer identification, conversation tracking, AI-assisted customer understanding, response delivery, and human-led escalation management across multiple communication channels.

The CRM is designed to provide operational continuity when customers interact with NovaMind Academy through:

- Email.
- WhatsApp.
- Website chat.

Rather than treating each communication channel as an isolated support environment, the system uses shared customer identifiers and centralized records to support a unified customer experience.

---

## 2. Documentation Scope

This document describes:

- CRM architecture.
- Worksheet responsibilities.
- Implemented field mappings.
- Logical data relationships.
- Customer identification.
- Conversation history.
- Cross-channel continuity.
- AI understanding records.
- Escalation management.
- Data integrity considerations.
- Security and privacy.
- Future database improvements.

The field dictionaries are based on mappings and references within the exported n8n workflows.

They are not an independently verified inventory of every column in the original live spreadsheet.

The logical data types described in this document represent intended usage rather than database-enforced column types.

---

## 3. CRM Design Objectives

| Objective | Description |
|---|---|
| Centralized customer information | Maintain customer identity information within a shared CRM |
| Customer recognition | Identify returning customers using available contact identifiers |
| Conversation continuity | Preserve relevant interaction history |
| Multi-channel support | Connect customer interactions across supported communication channels |
| AI context management | Provide relevant customer and conversation information to the AI engine |
| Human escalation | Record issues requiring human intervention |
| Operational visibility | Support customer service monitoring and case management |
| Traceability | Associate customer interactions with message and escalation identifiers |
| Maintainability | Separate customer, conversation, escalation, and knowledge records |

---

## 4. CRM Architecture

Google Sheets provides the centralized storage layer for the original implementation.

The CRM contains four primary operational worksheets.

| Worksheet | Responsibility |
|---|---|
| Customers | Customer identity and relationship information |
| Conversations | Customer interactions and processing outcomes |
| Escalations | Human support cases and case management information |
| Knowledge Base | Reference information used during AI understanding |

An additional backup worksheet may be maintained for controlled administrative purposes.

### 4.1 High-Level CRM Architecture

```mermaid
flowchart TD
    A[Email] --> D[Central Customer Identification]
    B[WhatsApp] --> D
    C[Website Chat] --> D

    D --> E[Customers]
    D --> F[Conversations]

    F --> G[AI Understanding Engine]
    E --> G
    H[Knowledge Base] --> G

    G --> F
    G --> I[Escalation Handler]

    I --> J[Escalations]
    I --> E
    I --> F

    K[Response Delivery Router] --> F

    L[Human Support Dashboard] <--> M[Dashboard API]
    M <--> J
    E --> M
```

The diagram represents logical data interactions rather than a complete node-level execution sequence.

---

## 5. Logical Entity Relationships

The CRM uses shared identifiers to establish relationships between operational records.

### 5.1 Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMERS ||--o{ CONVERSATIONS : has
    CUSTOMERS ||--o{ ESCALATIONS : associated_with
    CONVERSATIONS ||--o{ ESCALATIONS : may_trigger

    CUSTOMERS {
        string Customer_ID PK
        string Name
        string Email
        string Phone
        string Customer_Status
        string Channels_Used
        string Escalation_Status
    }

    CONVERSATIONS {
        string Conversation_ID
        string Customer_ID FK
        string Message_ID
        string Session_ID
        string Channel
        string Message
        string Response_Status
    }

    ESCALATIONS {
        string Escalation_ID PK
        string Customer_ID FK
        string Message_ID FK
        string Issue_Category
        string Escalation_Status
        string Assigned_Agent
    }

    KNOWLEDGE_BASE {
        string Topic
        string Question
        string Answer
    }
```

The primary-key and foreign-key annotations describe intended logical relationships.

Google Sheets does not enforce relational database constraints, referential integrity, or uniqueness automatically.

The Knowledge Base operates as a shared reference resource rather than a customer-specific relational entity.

### 5.2 Relationship Summary

| Relationship | Logical Cardinality |
|---|---|
| Customer to conversations | One-to-many |
| Customer to escalations | One-to-many |
| Originating message to escalations | Zero or more associated cases |
| Knowledge Base to AI engine | Shared reference information |

The escalation relationship represents the originating message reference. Subsequent interactions may contribute to an existing escalation without creating a new escalation record.

---

## 6. Identifier Strategy

Identifiers provide continuity between the communication, automation, and data management layers.

### 6.1 Identifier Dictionary

| Identifier | Purpose |
|---|---|
| Customer_ID | Identifies a customer record |
| Conversation_ID | Identifies a conversation record |
| Message_ID | Identifies a specific customer message |
| Session_ID | Associates interactions with a communication session |
| Escalation_ID | Identifies a human support case |

### 6.2 Identifier Responsibilities

The customer identifier provides the primary logical connection between customer profiles, conversation history, and escalation records.

The message identifier supports targeted updates to conversation records.

The session identifier provides additional interaction context.

The escalation identifier supports case-specific retrieval and administrative updates.

These identifiers serve different operational purposes and should not be treated as interchangeable.

### 6.3 Identifier Relationships

```mermaid
flowchart TD
    A[Customer_ID] --> B[Conversation Records]
    A --> C[Escalation Records]

    B --> D[Conversation_ID]
    B --> E[Message_ID]
    B --> F[Session_ID]

    C --> G[Escalation_ID]
    E --> C
```

### 6.4 Identifier Management Considerations

Recommended practices include:

- Preserve identifiers during record updates.
- Avoid using spreadsheet row numbers as permanent business identifiers.
- Validate identifiers before targeted updates.
- Check for duplicate identifiers.
- Avoid changing customer identifiers when communication channels change.
- Preserve originating message references where applicable.
- Use consistent identifier formats across integrations.

The prototype uses workflow-generated identifiers and matching logic. Database-level uniqueness guarantees require additional controls.

---

## 7. Customers Worksheet

### 7.1 Purpose

The Customers worksheet maintains centralized customer identity and relationship information.

It supports:

- New customer registration.
- Existing customer identification.
- Customer contact information.
- Communication channel tracking.
- Interaction history summaries.
- Customer-level escalation context.

### 7.2 Record Granularity

The intended record structure is one customer profile per identified customer.

Multiple customer messages may reference the same customer profile.

The workflow attempts to recognize existing customers before creating new customer records.

### 7.3 Customer Data Dictionary

The following fields are present in the workflow mappings.

| Field | Logical Type | Description |
|---|---|---|
| Customer_ID | Text | Customer identifier |
| Name | Text | Customer name |
| Email | Text | Customer email address |
| Phone | Text | Customer telephone number |
| Preferred_Channel | Text | Preferred or initially recorded communication channel |
| First_Interaction | DateTime | First recorded customer interaction |
| Last_Interaction | DateTime | Most recent recorded customer interaction |
| Customer_Status | Text | Customer relationship status |
| Total_Messages | Integer | Recorded customer message count |
| Channels_Used | Text | Communication channels associated with the customer |
| Created_At | DateTime | Customer record creation timestamp |
| Updated_At | DateTime | Customer record update timestamp |
| Notes | Text | Additional customer context |
| Escalation_Status | Text | Customer-level escalation status |
| Escalation_Reason | Text | Reason associated with customer escalation |
| Escalation_Date | DateTime | Recorded escalation timestamp |

### 7.4 Header Compatibility Note

The exported customer creation workflow contains a leading tab character in the mapping key associated with `First_Interaction`.

The display name in this document omits that whitespace for readability.

During configuration:

1. Inspect the actual spreadsheet header.
2. Inspect the corresponding Google Sheets node mapping.
3. Ensure both use the same field name.
4. Refresh the node mapping if the header is corrected.
5. Validate customer creation using synthetic data.

Do not assume that visually similar spreadsheet headers are identical.

### 7.5 Customer Record Creation

When no applicable customer match is identified, the workflow prepares a new customer record.

The creation process includes:

- Generating a customer identifier.
- Recording available contact information.
- Recording communication channel information.
- Initializing interaction information.
- Recording applicable timestamps.
- Preparing customer context for downstream processing.

### 7.6 Customer Record Updates

When an existing customer is identified, the workflow can update relevant customer information.

Examples include:

- Customer name.
- Available email or telephone information.
- Last interaction timestamp.
- Total message count.
- Communication channels used.
- Customer notes.
- Record update timestamp.

The customer identifier supports continuity between existing and subsequent interactions.

---

## 8. Customer Identification and Duplicate Prevention

### 8.1 Identification Strategy

The Central Customer Identification and CRM workflow uses available email and telephone information to identify existing customers.

The original workflow prioritizes email-based matching before attempting telephone-based matching.

### 8.2 Customer Identification Process

```mermaid
flowchart TD
    A[Incoming Customer Message] --> B[Extract Lookup Fields]
    B --> C[Search Customer by Email]
    C --> D{Email Match Found?}

    D -->|Yes| E[Update Existing Customer]
    D -->|No| F[Search Customer by Phone]

    F --> G{Phone Match Found?}
    G -->|Yes| E
    G -->|No| H[Generate Customer ID]

    H --> I[Create Customer Record]

    E --> J[Build Customer Context]
    I --> J

    J --> K[Log Conversation]
```

### 8.3 Contact Normalization

Contact normalization supports consistent customer lookup.

Relevant considerations include:

- Removing unintended whitespace.
- Consistent email representation.
- Consistent telephone number representation.
- Country-code handling.
- Preserving valid contact information.
- Handling missing identifiers.

The original implementation contains telephone normalization logic, including Nigeria-oriented number handling.

International deployments should review and adapt this logic to their supported customer regions.

### 8.4 Duplicate Prevention Limitations

Customer lookup reduces the likelihood of creating unnecessary duplicate profiles.

However, lookup-before-create logic does not guarantee complete duplicate prevention.

Potential limitations include:

- Missing contact information.
- Different telephone number formats.
- Changed customer email addresses.
- Shared contact details.
- Simultaneous incoming messages.
- Existing duplicate spreadsheet records.
- Inconsistent normalization between lookup and storage.

The exported workflow should be reviewed to ensure telephone values are stored and searched using compatible representations.

### 8.5 Identity Verification

Customer record matching is not equivalent to verified customer authentication.

A matching email address or telephone number alone should not authorize access to sensitive account information.

Production deployments should introduce appropriate identity verification before exposing protected customer data or performing sensitive account actions.

---

## 9. Conversations Worksheet

### 9.1 Purpose

The Conversations worksheet records customer messages and applicable processing outcomes.

It provides the historical interaction context used by the AI Understanding Engine and supports operational traceability.

### 9.2 Record Granularity

The intended structure is a conversation record associated with an individual incoming message.

Subsequent AI processing and response delivery operations update the applicable record using its message identifier.

### 9.3 Conversation Data Dictionary

| Field | Logical Type | Description |
|---|---|---|
| Conversation_ID | Text | Conversation record identifier |
| Customer_ID | Text | Associated customer identifier |
| Channel | Text | Communication channel |
| Message_ID | Text | Individual message identifier |
| Message | Text | Incoming customer message |
| Sender_Type | Text | Sender classification |
| Timestamp | DateTime | Message timestamp |
| Intent | Text | Customer intent classification |
| Response_Status | Text | Current response processing or delivery outcome |
| Handled_By | Text | Handling responsibility or processing classification |
| Created_At | DateTime | Conversation record creation timestamp |
| Session_ID | Text | Associated communication session |
| AI_Response | Text | AI-generated or controlled response information |
| Context_Used | Text | Context utilization classification |
| Escalation_Flag | Text | Escalation-related processing indicator |

### 9.4 Conversation Record Lifecycle

```mermaid
flowchart TD
    A[Incoming Message] --> B[Create Conversation Record]
    B --> C[Retrieve Customer History]
    C --> D[AI Understanding]
    D --> E[Update Conversation Record]

    E --> F{Human Review Required?}

    F -->|Yes| G[Escalation Processing]
    F -->|No| H[Eligible Response Processing]

    G --> I[Update Escalation Information]
    H --> J[Response Delivery Router]

    J --> K[Record Delivery Outcome]
```

Existing escalation context may alter the normal AI processing path.

The diagram summarizes the principal record lifecycle rather than every conditional execution branch.

### 9.5 Message-Level Updates

The original implementation uses `Message_ID` as a matching field for multiple conversation update operations.

These operations include:

- Recording AI understanding.
- Recording AI response information.
- Updating response status.
- Updating handling information.
- Recording context usage.
- Recording escalation flags.
- Recording supported delivery outcomes.

The WhatsApp delivery workflow also contains append-or-update operations using the message identifier.

A production implementation should validate that such operations cannot unintentionally create incomplete conversation records.

---

## 10. Cross-Channel Conversation Continuity

### 10.1 Purpose

Customers may begin a conversation through one communication channel and continue through another.

The CRM supports continuity by associating applicable interactions with the same customer identifier.

### 10.2 Cross-Channel Context Flow

```mermaid
flowchart TD
    A[Website Chat Interaction] --> D[Customer Identification]
    B[Email Interaction] --> D
    C[WhatsApp Interaction] --> D

    D --> E[Shared Customer Profile]
    E --> F[Customer_ID]
    F --> G[Conversation History]
    G --> H[AI Context Preparation]
    H --> I[Context-Aware Response]
```

### 10.3 Illustrative Customer Journey

The following example uses synthetic customer information.

| Interaction | Channel | Customer Reference | Context |
|---|---|---|---|
| First inquiry | Website chat | CUST-DEMO-001 | Customer requests course information |
| Follow-up | WhatsApp | CUST-DEMO-001 | Customer asks about the recommended course |
| Additional inquiry | Email | CUST-DEMO-001 | Customer asks about enrollment |

When the customer is successfully recognized, the AI engine can use relevant previous interactions to support continuity.

The example identifiers are illustrative and do not represent the exact identifier-generation format of the workflows.

### 10.4 Continuity Requirements

Successful cross-channel continuity depends on:

- Available matching contact information.
- Consistent customer identifiers.
- Correct conversation record association.
- Relevant conversation history.
- Accurate customer context preparation.
- Appropriate privacy controls.

Changing communication channels does not automatically establish identity when matching information is unavailable.

---

## 11. AI Understanding Data

### 11.1 Purpose

The AI Understanding Engine combines customer information, conversation history, knowledge resources, and the current customer message to prepare a structured understanding result.

### 11.2 AI Processing Context

Relevant runtime information includes:

| Runtime Field | Responsibility |
|---|---|
| customer_id | Customer association |
| customer_name | Customer context |
| customer_email | Available email information |
| customer_phone | Available telephone information |
| current_channel | Current communication channel |
| current_message | Message being processed |
| message_id | Message reference |
| session_id | Session reference |
| conversation_history | Relevant previous interactions |
| intent | Customer request classification |
| urgency | Urgency classification |
| sentiment | Customer sentiment classification |
| requires_human | Human intervention requirement |
| escalation_type | Escalation classification |
| suggested_response | Proposed customer response |

These are runtime data elements and should not all be interpreted as physical Conversations worksheet headers.

### 11.3 Runtime and Persistent Data

The workflow transforms selected AI output fields into persistent CRM records.

| AI or Processing Information | CRM Destination |
|---|---|
| Intent classification | Conversations.Intent |
| Proposed or controlled response | Conversations.AI_Response |
| Processing outcome | Conversations.Response_Status |
| Handling classification | Conversations.Handled_By |
| Context utilization | Conversations.Context_Used |
| Escalation indicator | Conversations.Escalation_Flag |
| Escalation urgency | Escalations.Urgency |
| Escalation classification | Escalations.Escalation_Type |
| Escalation explanation | Escalations.Escalation_Reason |

Sentiment and other runtime information may support processing decisions without being stored as dedicated columns in every conversation record.

### 11.4 AI Data Processing Flow

```mermaid
flowchart TD
    A[Customer Profile] --> E[Context Preparation]
    B[Conversation History] --> E
    C[Current Message] --> E
    D[Knowledge Base] --> E

    E --> F[AI Understanding]
    F --> G[Parse and Validate Output]

    G --> H[Conversation Update]
    G --> I{Human Review Required?}

    I -->|Yes| J[Escalation Record Processing]
    I -->|No| K[Eligible AI Response]
```

### 11.5 AI Data Integrity

AI-generated classifications and responses remain subject to:

- Knowledge quality.
- Context accuracy.
- Workflow validation.
- Business rules.
- Existing escalation conditions.
- External service availability.

Structured AI output does not guarantee factual accuracy.

Sensitive customer actions and uncertain responses require appropriate human review and additional safeguards.

---

## 12. Escalations Worksheet

### 12.1 Purpose

The Escalations worksheet maintains customer support cases requiring human intervention.

It provides the data foundation for the Human Support Dashboard and associated case management operations.

### 12.2 Escalation Data Dictionary

| Field | Logical Type | Description |
|---|---|---|
| Escalation_ID | Text | Human support case identifier |
| Customer_ID | Text | Associated customer identifier |
| Message_ID | Text | Originating message reference |
| Issue_Category | Text | Issue classification |
| Escalation_Status | Text | Current case status |
| Escalation_Type | Text | Escalation classification |
| Escalation_Reason | Text | Reason human intervention is required |
| Urgency | Text | Issue urgency |
| AI_Summary | Text | AI-assisted case summary |
| Current_Message | Text | Relevant customer message |
| Channel | Text | Recorded communication channel |
| Created_At | DateTime | Case creation timestamp |
| Updated_At | DateTime | Most recent case update timestamp |
| Assigned_Agent | Text | Responsible support agent |
| Resolution_Notes | Text | Recorded resolution information |
| Resolved_At | DateTime | Recorded resolution timestamp |
| Reopen_Reason | Text | Reason an eligible resolved case was reopened |

### 12.3 Escalation Record Creation

When a customer issue requires human intervention, the escalation workflow prepares the relevant customer and issue information.

The workflow can:

- Retrieve customer information.
- Retrieve conversation history.
- Prepare an escalation summary.
- Check for an applicable existing issue.
- Create or update an escalation record.
- Update related customer and conversation information.
- Send supported internal notifications.

### 12.4 Existing Escalation Management

The workflow includes logic for identifying applicable existing issue escalations.

This supports continued handling of related customer issues without necessarily creating a separate case for every message.

The exact matching conditions are defined within the Escalation Handler workflow.

This behavior should not be interpreted as a guarantee of complete issue deduplication.

---

## 13. Escalation Lifecycle Data

### 13.1 Case Status Model

The Human Support Dashboard supports case management involving the following principal statuses:

| Status | Meaning |
|---|---|
| open | Case is available for human support handling |
| in_progress | Case is being handled |
| resolved | Case has been recorded as resolved |

### 13.2 Escalation Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> Open

    Open --> InProgress: Agent begins handling
    Open --> Resolved: Case resolved
    InProgress --> Resolved: Resolution recorded
    Resolved --> Open: Reopened with reason
```

Agent assignment and reassignment are separate case management operations.

### 13.3 Dashboard Data Updates

| Operation | Principal Fields Updated |
|---|---|
| Assign or reassign agent | Assigned_Agent, Updated_At |
| Update case status | Escalation_Status, Updated_At |
| Resolve case | Escalation_Status, Resolution_Notes, Resolved_At, Updated_At |
| Reopen case | Escalation_Status, Reopen_Reason, Resolved_At, Updated_At |

The operations use `Escalation_ID` to identify the applicable case.

### 13.4 Resolution Management

The resolution operation supports recording resolution notes and updating the applicable escalation record.

Resolution information provides operational context for subsequent case review.

### 13.5 Reopening Management

The reopening operation supports:

- Returning an eligible resolved case to an open state.
- Recording the reopening reason.
- Clearing the previous resolved timestamp.
- Preserving existing assignment information.
- Preserving previously recorded resolution notes.

The current worksheet structure does not provide a complete immutable history of every historical resolution and reopening event.

A separate case event history would be appropriate for production-grade auditing.

### 13.6 Customer-Level and Case-Level Escalation Status

The Customers worksheet and Escalations worksheet both contain escalation-related information.

These fields serve different purposes.

| Data Location | Responsibility |
|---|---|
| Customers.Escalation_Status | Customer-level escalation context |
| Escalations.Escalation_Status | Status of an individual support case |
| Conversations.Escalation_Flag | Escalation-related message processing context |

These fields should not automatically be treated as interchangeable.

The dashboard case mutation operations primarily update Escalations records.

A dashboard case status change should not be assumed to automatically reconcile every customer-level or conversation-level escalation field.

Production deployments should define explicit synchronization and reconciliation rules.

---

## 14. Knowledge Base Worksheet

### 14.1 Purpose

The Knowledge Base provides reference information used by the AI Understanding Engine.

It supports consistent responses to routine customer inquiries.

### 14.2 Knowledge Base Data Dictionary

The following fields are referenced by the knowledge preparation logic.

| Field | Logical Type | Description |
|---|---|---|
| Topic | Text | Knowledge category |
| Question | Text | Customer question or reference inquiry |
| Answer | Text | Corresponding reference information |

### 14.3 Illustrative Knowledge Categories

| Category | Example Information |
|---|---|
| Course information | Available courses and learning content |
| Pricing | Course prices and subscription information |
| Enrollment | Enrollment-related guidance |
| Refund policy | Applicable refund information |
| Support availability | Customer support operating hours |
| General inquiries | Common customer questions |

### 14.4 Knowledge Processing

The original workflow retrieves knowledge rows and organizes usable question-and-answer entries by topic.

The knowledge package is combined with relevant customer and conversation context.

The workflow also includes embedded course catalog and policy information.

Consequently, the Knowledge Base worksheet is not the only source of business reference information in the original implementation.

### 14.5 Knowledge Preparation Flow

```mermaid
flowchart TD
    A[Knowledge Base Rows] --> B[Extract Topic]
    B --> C[Extract Question and Answer]
    C --> D[Group by Topic]
    D --> E[Build Knowledge Package]

    F[Embedded Business Information] --> E
    G[Customer Context] --> E

    E --> H[AI Understanding Engine]
```

### 14.6 Knowledge Governance

Recommended practices include:

- Review knowledge content regularly.
- Remove outdated information.
- Maintain consistent policy information.
- Restrict editing access.
- Validate answers before publication.
- Review conflicting reference information.
- Avoid including unnecessary customer information.

Future improvements may include knowledge ownership, approval status, versioning, effective dates, and review timestamps.

These are recommended extensions rather than confirmed fields in the original worksheet.

---

## 15. Workflow-to-CRM Mapping

The following table summarizes the principal data responsibilities of the seven modular workflows.

| Workflow | Customers | Conversations | Escalations | Knowledge Base |
|---|---|---|---|---|
| 01 — Email Intake | Indirect | Indirect | Indirect | None |
| 02 — WhatsApp Intake | Indirect | Indirect | Indirect | None |
| 03 — Central Customer Identification and CRM | Read / Create / Update | Create | None directly | None |
| 04 — AI Understanding Engine | Read | Read / Update | Through escalation integration | Read |
| 05 — Escalation Handler | Read / Update | Read / Update | Read / Create / Update | None |
| 06 — Response Delivery Router | None directly | Update / Append or Update | None directly | None |
| 07 — Human Support Dashboard API | Read | None directly | Read / Update | None |

Indirect operations occur through connected downstream workflows.

### 15.1 Workflow References

- [01 — Email Intake](../workflows/01-email-intake.json)
- [02 — WhatsApp Intake](../workflows/02-whatsapp-intake.json)
- [03 — Central Customer Identification and CRM](../workflows/03-central-customer-identification-crm.json)
- [04 — AI Understanding Engine](../workflows/04-ai-understanding-engine.json)
- [05 — Escalation Handler](../workflows/05-escalation-handler.json)
- [06 — Response Delivery Router](../workflows/06-response-delivery-router.json)
- [07 — Human Support Dashboard API](../workflows/07-human-support-dashboard-api.json)

---

## 16. Record Matching Strategy

Different CRM operations use different matching fields.

| Operation | Matching Field |
|---|---|
| Customer lookup by email | Email |
| Customer lookup by telephone | Phone |
| Existing customer update after email match | Email |
| Existing customer update after telephone match | Phone |
| Customer history retrieval | Customer_ID |
| Customer escalation context update | Customer_ID |
| AI conversation update | Message_ID |
| Conversation escalation update | Message_ID |
| Response delivery record update | Message_ID |
| Individual escalation retrieval | Escalation_ID |
| Escalation case update | Escalation_ID |

### 16.1 Record Matching Principles

Correct matching is essential to prevent updates from affecting unrelated records.

Recommended validation includes:

- Confirming that matching values are present.
- Checking that identifiers reference the intended records.
- Reviewing duplicate matches.
- Preserving identifiers across workflow boundaries.
- Validating the updated record after processing.
- Avoiding broad updates without explicit matching criteria.

---

## 17. Response Delivery Data

### 17.1 Purpose

Response delivery information supports visibility into the processing and delivery of customer responses.

The Response Delivery Router handles eligible response packages across supported communication channels.

### 17.2 Delivery Logging

The router includes logging operations for supported outcomes involving:

- Website chat response processing.
- Email delivery processing.
- WhatsApp delivery processing.
- Missing email information.
- Missing telephone information.
- Unsupported communication channels.
- External delivery failures.

Relevant updates are associated with conversation message identifiers.

### 17.3 Response Status Interpretation

The `Response_Status` field represents workflow processing or delivery-related information.

Its interpretation depends on the applicable workflow branch and configured status value.

An API request being accepted does not necessarily prove that the customer received or read the response.

Production delivery reporting should distinguish:

- Response generated.
- Delivery attempted.
- Provider accepted.
- Delivery confirmed.
- Delivery failed.
- Customer read confirmation, where available.

These distinctions represent recommended reporting improvements and should not be assumed to exist as separate implemented statuses.

---

## 18. Synthetic CRM Data Examples

The following examples demonstrate logical record relationships.

They contain synthetic information and are not exports of real customer records.

### 18.1 Example Customer Record

| Field | Example Value |
|---|---|
| Customer_ID | CUST-DEMO-001 |
| Name | Demo Customer |
| Email | customer@example.com |
| Phone | Not provided |
| Preferred_Channel | chat |
| Channels_Used | chat, email |
| Total_Messages | 2 |

### 18.2 Example Conversation Records

| Message_ID | Customer_ID | Channel | Message |
|---|---|---|---|
| MSG-DEMO-001 | CUST-DEMO-001 | chat | How long does the AI Fundamentals course take? |
| MSG-DEMO-002 | CUST-DEMO-001 | email | I need assistance accessing my course. |

### 18.3 Example Escalation Record

| Field | Example Value |
|---|---|
| Escalation_ID | ESC-DEMO-001 |
| Customer_ID | CUST-DEMO-001 |
| Message_ID | MSG-DEMO-002 |
| Issue_Category | Course access |
| Escalation_Status | open |
| Escalation_Reason | Customer requires account access assistance |

The example identifiers and classifications are descriptive. They should not be interpreted as exact workflow-generated values or exhaustive permitted classifications.

### 18.4 Example Record Relationships

```mermaid
flowchart TD
    A[Customer CUST-DEMO-001]

    A --> B[Message MSG-DEMO-001]
    A --> C[Message MSG-DEMO-002]

    B --> D[Routine Course Inquiry]
    C --> E[Course Access Issue]

    E --> F[Escalation ESC-DEMO-001]
    F --> G[Human Support Dashboard]
```

---

## 19. Data Integrity and Quality Management

### 19.1 Data Quality Objectives

| Dimension | Objective |
|---|---|
| Accuracy | Records reflect available customer information correctly |
| Completeness | Required operational information is present |
| Consistency | Shared identifiers and field formats remain compatible |
| Uniqueness | Unnecessary duplicate records are minimized |
| Timeliness | Relevant records are updated during supported operations |
| Traceability | Customer messages and cases can be associated with relevant identifiers |
| Validity | Values comply with applicable workflow requirements |

### 19.2 Recommended Validation Controls

| Validation Area | Recommended Control |
|---|---|
| Customer identifier | Check presence and uniqueness |
| Message identifier | Validate before targeted updates |
| Escalation identifier | Confirm applicable case exists |
| Email | Normalize and validate format |
| Telephone | Apply consistent international normalization |
| Communication channel | Validate against supported channels |
| Case status | Validate permitted status values and transitions |
| Timestamps | Use consistent formats and time zones |
| Message count | Reconcile against applicable conversation records |
| Knowledge entries | Validate question-and-answer completeness |

### 19.3 Spreadsheet-Specific Considerations

Google Sheets provides accessible and flexible data storage but requires careful operational management.

Potential issues include:

- Accidental header changes.
- Manual record modifications.
- Duplicate identifiers.
- Inconsistent cell formats.
- Formula interpretation of untrusted text.
- Concurrent record updates.
- Partial workflow execution.
- API quotas and service limits.

Recommended controls include protected header rows, restricted editing access, consistent formatting, validation rules, and periodic reconciliation.

Untrusted customer text should be handled safely to prevent unintended spreadsheet formula execution.

---

## 20. Data Validation and Testing

The following scenarios provide a recommended CRM validation checklist.

They are not presented as an independent test report for the sanitized repository exports.

| Test | Expected Outcome |
|---|---|
| New customer inquiry | Customer and conversation records are created |
| Returning customer by email | Applicable existing customer is recognized |
| Returning customer by telephone | Applicable existing customer is recognized |
| Cross-channel follow-up | Relevant customer history remains associated |
| AI understanding | Correct conversation record receives processing information |
| Human escalation | Applicable escalation information is recorded |
| Existing issue follow-up | Applicable existing case is handled according to matching rules |
| Agent assignment | Intended escalation record receives assignment information |
| Status update | Intended case status is updated |
| Resolution | Resolution information is recorded |
| Reopening | Eligible case returns to open status with reopening information |
| Response delivery | Supported processing or delivery outcome is recorded |
| Invalid identifier | Unrelated records are not modified |
| Missing contact information | Applicable validation or fallback behavior occurs |

### 20.1 Validation Process

```mermaid
flowchart TD
    A[Prepare Synthetic Customer Data]
    A --> B[Submit Controlled Interaction]
    B --> C[Inspect Workflow Execution]
    C --> D[Review CRM Records]

    D --> E{Expected Record Changes?}

    E -->|Yes| F[Document Validation Result]
    E -->|No| G[Inspect Matching and Mapping]

    G --> H[Apply Controlled Correction]
    H --> B
```

### 20.2 Validation Evidence

Relevant evidence may include:

- n8n execution screenshots.
- Customer record screenshots.
- Conversation record screenshots.
- Escalation record screenshots.
- Dashboard case management screenshots.
- Internal notification screenshots.
- Customer response screenshots.

Public evidence should use synthetic or appropriately redacted information.

---

## 21. Operational Reporting Opportunities

The CRM provides a foundation for customer support reporting.

Potential reporting areas include:

| Metric | Potential Data Source |
|---|---|
| Customer volume | Customers worksheet |
| Incoming message volume | Conversations worksheet |
| Channel distribution | Conversations.Channel |
| Common customer intents | Conversations.Intent |
| Escalation volume | Escalations worksheet |
| Open support cases | Escalations.Escalation_Status |
| Agent workload | Escalations.Assigned_Agent |
| Issue distribution | Escalations.Issue_Category |
| Recorded response outcomes | Conversations.Response_Status |
| Case resolution duration | Escalations.Created_At and Resolved_At |

### 21.1 Reporting Limitations

The original CRM does not establish a complete production analytics platform.

Reliable reporting may require:

- Additional event timestamps.
- Consistent status definitions.
- Historical case events.
- Confirmed delivery information.
- Defined measurement periods.
- Duplicate reconciliation.
- Explicit metric calculation rules.

Metrics such as customer satisfaction, first response time, SLA compliance, automation containment rate, and first-contact resolution require appropriate instrumentation and measurement definitions.

No production performance improvements are claimed without measured evidence.

---

## 22. Data Security and Privacy

The CRM may contain customer contact information, customer messages, support case details, and AI-generated summaries.

These records require appropriate protection.

### 22.1 Recommended Access Controls

- Restrict spreadsheet access to authorized personnel.
- Use dedicated integration credentials.
- Apply least-privilege permissions.
- Protect administrative dashboard functionality.
- Validate authorization before case management operations.
- Avoid unrestricted public spreadsheet sharing.
- Restrict access to sensitive workflow execution data.

### 22.2 Data Minimization

Collect and retain only information necessary for the intended customer support operation.

Avoid storing unnecessary sensitive information in:

- Customer notes.
- Conversation messages.
- AI prompts.
- Escalation summaries.
- Workflow execution logs.
- Public demonstration materials.

### 22.3 Public Repository Safety

The public repository should not contain:

- Live customer records.
- Personal telephone numbers.
- Private customer email addresses.
- API keys.
- Access tokens.
- Private spreadsheet identifiers.
- Private webhook endpoints.
- Sensitive execution payloads.
- Unredacted customer support screenshots.

Use sanitized workflow exports and synthetic sample records.

### 22.4 Retention and Deletion

A production deployment should establish:

- Customer data retention periods.
- Conversation history retention policies.
- Escalation record retention policies.
- Authorized deletion procedures.
- Backup retention requirements.
- Procedures for handling applicable privacy requests.

These policies must reflect the operational and legal requirements of the deployment environment.

---

## 23. Backup and Recovery

A backup worksheet or controlled spreadsheet export can support administrative recovery.

However, maintaining a backup worksheet alone does not establish a complete backup and disaster recovery strategy.

Recommended improvements include:

- Scheduled backups.
- Restricted backup access.
- Versioned exports.
- Defined recovery procedures.
- Backup retention policies.
- Periodic restoration testing.
- Protection against unauthorized modification.

Backups containing customer information should receive equivalent privacy and security protection.

---

## 24. Current Implementation Limitations

The Google Sheets CRM is suitable for demonstrating the original prototype's centralized customer support data architecture.

The implementation has limitations that should be considered before production deployment.

| Limitation | Consideration |
|---|---|
| No database-enforced unique keys | Duplicate records require workflow or administrative controls |
| No enforced foreign keys | Record relationships depend on consistent identifiers |
| Limited transactional guarantees | Related worksheet updates may partially succeed |
| Concurrent updates | Simultaneous operations may cause inconsistent values |
| Spreadsheet API limits | Higher message volumes may require alternative storage |
| Manual editing risks | Spreadsheet changes can affect workflow behavior |
| Limited historical case events | Current case fields do not provide a complete immutable audit trail |
| Identity matching limitations | Contact matching does not establish authenticated identity |
| Status synchronization | Customer-level and case-level escalation fields require reconciliation |
| Data retention | Formal retention and deletion controls require additional implementation |

The prototype should not be represented as a fully production-hardened CRM.

---

## 25. Future Data Architecture Improvements

A future implementation may migrate the centralized data layer to a relational database or another suitable managed data platform.

Potential improvements include:

- Database-enforced primary keys.
- Foreign-key constraints.
- Unique identifier constraints.
- Transactional record updates.
- Indexed customer lookups.
- Separate customer identity records.
- Dedicated conversation and message entities.
- Immutable escalation event history.
- Role-based data access.
- Structured knowledge management.
- Delivery event tracking.
- Automated data reconciliation.
- Operational analytics.

### 25.1 Proposed Future Entity Model

The following diagram represents a proposed architecture, not the original implementation.

```mermaid
erDiagram
    CUSTOMERS ||--o{ CUSTOMER_IDENTITIES : has
    CUSTOMERS ||--o{ CONVERSATIONS : starts
    CONVERSATIONS ||--o{ MESSAGES : contains
    CUSTOMERS ||--o{ ESCALATIONS : associated_with
    ESCALATIONS ||--o{ ESCALATION_EVENTS : records
    MESSAGES ||--o{ DELIVERY_EVENTS : produces
    AGENTS ||--o{ ESCALATIONS : handles

    CUSTOMERS {
        string customer_id PK
        string name
        datetime created_at
    }

    CUSTOMER_IDENTITIES {
        string identity_id PK
        string customer_id FK
        string identity_type
        string identity_value
    }

    CONVERSATIONS {
        string conversation_id PK
        string customer_id FK
        datetime created_at
    }

    MESSAGES {
        string message_id PK
        string conversation_id FK
        string channel
        datetime created_at
    }

    ESCALATIONS {
        string escalation_id PK
        string customer_id FK
        string status
    }

    ESCALATION_EVENTS {
        string event_id PK
        string escalation_id FK
        string event_type
        datetime created_at
    }

    DELIVERY_EVENTS {
        string event_id PK
        string message_id FK
        string delivery_status
    }

    AGENTS {
        string agent_id PK
        string name
    }
```

The proposed model separates customer identity, conversation sessions, individual messages, case events, and delivery events to support stronger data integrity and operational traceability.

---

## 26. Business Value

The centralized CRM architecture demonstrates how structured data can support customer service automation and operational coordination.

| Business Area | Potential Value |
|---|---|
| Customer experience | More consistent communication across supported channels |
| Customer success | Improved visibility into previous customer interactions |
| Support operations | Centralized customer and case information |
| Human escalation | Structured handling of issues requiring intervention |
| Operational reporting | Foundation for customer support performance analysis |
| Process standardization | Consistent record creation and update responsibilities |
| Automation governance | Clearer separation between automated and human handling |
| Scalability planning | Defined pathway toward stronger data infrastructure |

These benefits describe the intended operational value of the architecture.

They do not represent independently measured production outcomes.

---

## 27. Related Documentation

- [Project README](../README.md)
- [System Architecture](system-architecture.md)
- [Workflow Implementation Guide](workflow-guide.md)
- [Setup and Configuration Guide](setup-guide.md)

Additional documentation may cover escalation lifecycle management and security considerations.

---

## 28. Conclusion

The NovaMind Academy CRM Data Model provides a structured foundation for connecting customer identity, multi-channel conversations, AI-assisted understanding, response processing, and human support case management.

The original Google Sheets implementation demonstrates how centralized customer information can support coordinated customer service workflows within a functional automation prototype.

Its modular design separates customer records, conversation records, escalation records, and knowledge resources while maintaining logical relationships through shared identifiers.

The architecture also establishes a pathway toward more robust data infrastructure, stronger integrity controls, improved security, and expanded operational reporting.

The project demonstrates the relationship between workflow automation, CRM design, customer experience, and human-centered support operations.

---

**NovaMind Academy — AI-Powered Multi-Channel Customer Support & Human Escalation System**

Developed as a portfolio project during the BigBrain n8n Internship.
