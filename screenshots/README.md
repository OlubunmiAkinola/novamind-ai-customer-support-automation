# NovaMind Academy — Screenshots and Visual Evidence

## AI-Powered Multi-Channel Customer Support & Human Escalation System

> Visual documentation of workflow automation, AI-assisted customer support, centralized CRM operations, multi-channel communication, and human-in-the-loop case management.

---

## Document Information

| Attribute | Details |
|---|---|
| Project | NovaMind Academy |
| Document | Screenshots and Visual Evidence |
| Developer | Olubunmi Akinola |
| Project Context | BigBrain n8n Internship |
| Automation Platform | n8n |
| AI Integration | OpenAI |
| CRM Storage | Google Sheets |
| Customer Interface | Lovable |
| Human Support Interface | Lovable |
| Communication Channels | Website Chat, Email, WhatsApp |
| Implementation Status | Functional Portfolio Prototype |
| Validation Approach | Controlled Functional and End-to-End Testing |

---

## Table of Contents

- [Overview](#1-overview)
- [Purpose of Visual Evidence](#2-purpose-of-visual-evidence)
- [System Overview](#3-system-overview)
- [Evidence Organization](#4-evidence-organization)
- [Workflow Architecture](#5-workflow-architecture)
- [Customer Communication Channels](#6-customer-communication-channels)
- [CRM and Customer Context](#7-crm-and-customer-context)
- [AI Understanding and Escalation](#8-ai-understanding-and-escalation)
- [Human Support Dashboard](#9-human-support-dashboard)
- [End-to-End Validation](#10-end-to-end-validation)
- [Evidence and Validation Mapping](#11-evidence-and-validation-mapping)
- [Screenshot Naming Convention](#12-screenshot-naming-convention)
- [Evidence Interpretation](#13-evidence-interpretation)
- [Security and Privacy](#14-security-and-privacy)
- [Evidence Limitations](#15-evidence-limitations)
- [Demonstration Video](#16-demonstration-video)
- [Related Documentation](#17-related-documentation)
- [About the Developer](#18-about-the-developer)

---

## 1. Overview

This directory is intended to contain the visual evidence supporting the NovaMind Academy AI-Powered Multi-Channel Customer Support and Human Escalation System.

The project demonstrates how workflow automation, artificial intelligence, centralized customer information, communication channels, and human support operations can work together within an integrated customer support architecture.

The visual evidence complements the project's technical documentation by illustrating applicable system components, customer interactions, workflow executions, operational records, and human support activities.

The project is presented as a functional portfolio prototype developed and evaluated through controlled testing.

Screenshots are added to this directory following appropriate review and sanitization.

---

## 2. Purpose of Visual Evidence

The visual documentation is intended to:

- Illustrate the implemented workflow architecture.
- Demonstrate applicable communication channel integrations.
- Provide evidence of customer identification and CRM operations.
- Illustrate AI-assisted customer understanding.
- Demonstrate applicable escalation processing.
- Show human support case management functionality.
- Support verification of dashboard and CRM updates.
- Provide context for representative end-to-end testing scenarios.
- Improve technical transparency.
- Support portfolio evaluation by recruiters, clients, and technical reviewers.

Visual evidence complements the implementation and technical documentation.

It does not replace formal testing, security assessment, or production acceptance procedures.

---

## 3. System Overview

The following diagram illustrates the principal system components represented within the visual evidence collection.

```mermaid
flowchart TD

    A[Website Chat]
    B[Email]
    C[WhatsApp]

    A --> D[Central Customer Identification and CRM]
    B --> D
    C --> D

    D --> E[AI Understanding Engine]

    E --> F{Human Intervention Required?}

    F -->|No| G[Response Delivery Router]
    F -->|Yes| H[Escalation Handler]

    H --> I[Internal Gmail Notification]
    H --> J[Escalation Records]

    J <--> K[Human Support Dashboard API]
    K <--> L[Human Support Dashboard]

    D <--> M[Google Sheets CRM]
    E <--> M
    J --- M

    G --> N[Eligible Customer Response]

    H -. Applicable Acknowledgment .-> N
```

The diagram represents the principal logical architecture rather than every individual workflow node or conditional execution branch.

---

## 4. Evidence Organization

The following directory structure is planned for organizing the visual evidence.

```text
screenshots/
│
├── README.md
│
├── 01-workflow-architecture/
│
├── 02-customer-channels/
│
├── 03-crm-and-customer-context/
│
├── 04-ai-and-escalation/
│
├── 05-human-support-dashboard/
│
└── 06-end-to-end-validation/
```

### 4.1 Evidence Categories

| Category | Evidence Focus |
|---|---|
| Workflow Architecture | n8n workflow implementation |
| Customer Channels | Website chat, email, and WhatsApp |
| CRM and Customer Context | Customer records, conversations, and knowledge information |
| AI and Escalation | AI classification, escalation processing, and notifications |
| Human Support Dashboard | Human case management operations |
| End-to-End Validation | Integrated system behavior and CRM synchronization |

### 4.2 Evidence Publication Status

The evidence registers in this document describe the planned screenshot collection.

An evidence item should only be considered published when its reviewed image has been uploaded to the corresponding repository directory.

---
### 4.5 Visual Evidence Publication Summary

| Category | Published Screenshots | Supporting README | Publication Status |
|---|---:|---|---|
| Workflow Architecture | 20 | Available | Published |
| Customer-Facing Website | 5 | Available | Published |
| Website Chat | 8 | Available | Published |
| Email Support | — | Pending | Pending |
| WhatsApp Support | — | Pending | Pending |
| CRM and Customer Context | — | Pending | Pending |
| AI and Escalation | — | Pending | Pending |
| Human Support Dashboard | — | Pending | Pending |
| End-to-End Validation | — | Pending | Pending |
| **Total Published** | **33** | **3 dedicated READMEs** | **3 of 9 categories** |

The published visual evidence currently includes all seven principal n8n workflows, the customer-facing website, and representative website chat interactions.

Additional evidence collections will be incorporated progressively following technical review, screenshot sanitization, documentation, and publication.

The publication summary reflects repository documentation progress rather than the overall implementation or functional validation status of the NovaMind Academy prototype.
## 5. Workflow Architecture

### 5.1 Purpose

Workflow architecture screenshots illustrate the modular n8n implementation supporting the NovaMind Academy customer support system.

The architecture separates communication intake, customer identification, AI understanding, escalation processing, response delivery, and human support operations.

### 5.2 Workflow Architecture Diagram

```mermaid
flowchart TD

    A[Email Intake]
    B[WhatsApp Intake]
    C[Website Chat Integration]

    A --> D[Central Customer Identification and CRM]
    B --> D
    C --> D

    D --> E[AI Understanding Engine]

    E --> F[Escalation Handler]

    D --> G[Response Delivery Router]

    F --> H[Escalation Records]

    H <--> I[Human Support Dashboard API]

    I <--> J[Human Support Dashboard]
```

Website chat is integrated with the centralized customer processing architecture.

It is not represented as an additional standalone exported intake workflow.

### 5.3 Workflow Evidence Register

All seven principal n8n workflows are represented in the published Workflow Architecture visual evidence collection.

The collection contains 20 screenshots, including complete workflow canvases and supplementary views illustrating important implementation details.

| Evidence ID | Workflow | Primary Screenshot | Screenshot Count | Publication Status |
|---|---|---|---:|---|
| WF-01 | Email Intake | [View Screenshot](./01-workflow-architecture/01-email-intake-workflow.png) | 1 | Published |
| WF-02 | WhatsApp Intake | [View Screenshot](./01-workflow-architecture/02-whatsapp-intake-workflow.png) | 1 | Published |
| WF-03 | Central Customer Identification and CRM | [View Screenshot](./01-workflow-architecture/03-central-customer-identification-crm.png) | 3 | Published |
| WF-04 | AI Understanding Engine | [View Screenshot](./01-workflow-architecture/04-ai-understanding-engine.png) | 3 | Published |
| WF-05 | Escalation Handler | [View Screenshot](./01-workflow-architecture/05-escalation-handler.png) | 3 | Published |
| WF-06 | Response Delivery Router | [View Screenshot](./01-workflow-architecture/06-response-delivery-router.png) | 4 | Published |
| WF-07 | Human Support Dashboard API | [View Screenshot](./01-workflow-architecture/07-human-support-dashboard-api.png) | 5 | Published |
| **Total** | **Seven workflows** | | **20** | **Published** |

#### Detailed Workflow Evidence

The dedicated Workflow Architecture documentation provides additional screenshots, architectural explanations, workflow responsibilities, integration diagrams, operational significance, and evidence interpretation guidance.

[View Complete Workflow Architecture Visual Evidence](./01-workflow-architecture/README.md)

The published workflow screenshots illustrate the implemented architecture and selected internal processing components.

They should not be interpreted as independently establishing successful execution of every possible workflow branch.

### 5.4 Validation Focus

The workflow screenshots are intended to illustrate:

- Modular workflow design.
- Workflow responsibilities.
- Conditional routing.
- Data transformation.
- CRM integration.
- AI processing.
- Human escalation.
- Response delivery.
- Dashboard integration.

Workflow canvas screenshots demonstrate implementation structure.

They do not independently establish successful runtime execution.

---

## 6. Customer Communication Channels

### 6.1 Purpose

The customer communication evidence illustrates the supported customer-facing channels.

The original prototype integrates:

- Website live chat.
- Email communication.
- WhatsApp communication.

### 6.2 Multi-Channel Communication Architecture

```mermaid
flowchart LR

    A[Website Chat]
    B[Email]
    C[WhatsApp]

    A --> D[Centralized Customer Processing]
    B --> D
    C --> D

    D --> E[Customer Context]
    D --> F[Conversation Records]
    D --> G[AI-Assisted Support]
```

### 6.3 Website and Website Chat Evidence

The customer-facing website and website chat are documented as separate but interconnected visual evidence collections.

#### 6.3.1 Customer-Facing Website

The published Customer-Facing Website evidence collection contains five screenshots.

| Evidence Reference | Visual Evidence |
|---|---|
| WEB-01 | [Homepage and Hero Section](./02-customer-facing-website/01-homepage-and-hero-section.png) |
| WEB-02 | [Course Catalogue and Pricing](./02-customer-facing-website/02-course-catalogue-and-pricing.png) |
| WEB-03 | [Academy Value and Learning Journey](./02-customer-facing-website/03-academy-value-and-learning-journey.png) |
| WEB-04 | [Frequently Asked Questions](./02-customer-facing-website/04-frequently-asked-questions.png) |
| WEB-05 | [Contact Support and Footer](./02-customer-facing-website/05-contact-support-and-footer.png) |

The collection illustrates the customer-facing environment through which prospective and existing customers can explore academy information, available courses, pricing, frequently asked questions, and customer support entry points.

**Publication Status:** Published.

[View Customer-Facing Website Visual Evidence](./02-customer-facing-website/README.md)

#### 6.3.2 Website Chat and AI-Assisted Customer Support

The published Website Chat evidence collection contains eight screenshots.

| Evidence Reference | Visual Evidence |
|---|---|
| CHAT-01 | [Customer Identification Form](./03-website-chat/01-customer-identification-form.png) |
| CHAT-02 | [Chat Welcome and Quick Actions](./03-website-chat/02-chat-welcome-and-quick-actions.png) |
| CHAT-03 | [Human Support Escalation Request](./03-website-chat/03-human-support-escalation-request.png) |
| CHAT-04 | [Existing Escalation Acknowledgment](./03-website-chat/04-existing-escalation-acknowledgment.png) |
| CHAT-05 | [Course Catalogue Inquiry](./03-website-chat/05-course-catalogue-inquiry.png) |
| CHAT-06 | [Contextual Course Follow-Up](./03-website-chat/06-contextual-course-follow-up.png) |
| CHAT-07 | [Independent Course Inquiry](./03-website-chat/07-independent-course-inquiry.png) |
| CHAT-08 | [Returning Customer Escalation Follow-Up](./03-website-chat/08-returning-customer-escalation-follow-up.png) |

The collection illustrates representative customer identification, AI-assisted communication, knowledge-informed responses, contextual follow-up interactions, human escalation acknowledgments, and returning customer support scenarios.

**Publication Status:** Published.

[View Website Chat and AI-Assisted Customer Support Evidence](./03-website-chat/README.md)

#### 6.3.3 Relationship Between Website and Website Chat

```mermaid
flowchart TD
    A["Customer"]
    B["Academy Website"]
    C["Website Chat"]
    D["Central CRM"]
    E["AI Engine"]
    F{"Human Help?"}
    G["AI Response"]
    H["Escalation"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|No| G
    F -->|Yes| H
```

The website provides the customer-facing information and support entry points.

Website chat connects customer interactions to centralized customer processing, AI-assisted understanding, and applicable human escalation functionality.

The diagram illustrates logical system relationships rather than every internal processing step.

Customer-facing screenshots demonstrate observable interactions. Correlated workflow execution and CRM evidence provide additional support for evaluating underlying system behavior.

### 6.4 Email Evidence

Email screenshots are intended to illustrate:

- Representative incoming customer inquiries.
- Applicable customer email responses.
- Email-triggered workflow processing.
- Relevant escalation scenarios.

### 6.5 WhatsApp Evidence

WhatsApp screenshots are intended to illustrate:

- Supported incoming customer messages.
- Applicable AI-assisted responses.
- Live communication channel integration.
- Relevant customer interaction continuity.

### 6.6 Planned Customer Channel Evidence Register

| Evidence ID | Evidence Description | Proposed Filename |
|---|---|---|
| CH-01 | NovaMind Academy website | `01-novamind-academy-website.png` |
| CH-02 | Website live chat interaction | `02-website-live-chat.png` |
| CH-03 | Customer email inquiry and response | `03-email-customer-interaction.png` |
| CH-04 | Live WhatsApp interaction | `04-whatsapp-customer-interaction.png` |

### 6.7 Validation References

Relevant functional validation references include:

- VAL-01 — Website live chat.
- VAL-02 — Email intake.
- VAL-03 — WhatsApp intake.
- VAL-13 — Channel-specific response delivery.

Refer to the [Testing and Validation documentation](../documentation/testing-and-validation.md) for observed outcomes and limitations.

---

## 7. CRM and Customer Context

### 7.1 Purpose

CRM evidence illustrates the centralized operational information supporting customer identification, conversation management, knowledge-informed responses, and human escalation.

### 7.2 Principal CRM Worksheets

| Worksheet | Operational Responsibility |
|---|---|
| Customers | Customer identification and profile information |
| Conversations | Customer interaction and applicable AI processing information |
| Escalations | Human support case management |
| Knowledge Base | Information supporting applicable customer responses |

### 7.3 Logical CRM Relationships

```mermaid
erDiagram

    CUSTOMERS ||--o{ CONVERSATIONS : has
    CUSTOMERS ||--o{ ESCALATIONS : associated_with
    CONVERSATIONS ||--o{ ESCALATIONS : may_trigger

    CUSTOMERS {
        string Customer_ID PK
    }

    CONVERSATIONS {
        string Message_ID
        string Customer_ID FK
        string Session_ID
    }

    ESCALATIONS {
        string Escalation_ID PK
        string Customer_ID FK
        string Message_ID
        string Escalation_Status
    }

    KNOWLEDGE_BASE {
        string Knowledge_Information
    }
```

The relationships represent the logical data architecture.

Google Sheets does not independently enforce relational database constraints.

### 7.4 CRM Evidence Register

The dedicated CRM and Customer Context visual evidence collection is planned to document the centralized operational records supporting customer identification, conversation management, knowledge-informed responses, and escalation processing.

| Evidence ID | Evidence Description | Proposed Filename | Publication Status |
|---|---|---|---|
| CRM-01 | Customers worksheet | `01-customers-worksheet.png` | Pending |
| CRM-02 | Conversations worksheet | `02-conversations-worksheet.png` | Pending |
| CRM-03 | Escalations worksheet | `03-escalations-worksheet.png` | Pending |
| CRM-04 | Knowledge Base worksheet | `04-knowledge-base-worksheet.png` | Pending |
| CRM-05 | Cross-channel customer continuity | `05-cross-channel-customer-continuity.png` | Pending |

**Planned Evidence Directory:** `06-crm-and-customer-context/`

The proposed filenames and evidence grouping may be refined during screenshot selection, technical review, and sanitization.

Publication status relates to the dedicated visual evidence collection and does not independently indicate implementation or functional testing status.

The register will be updated following publication of the reviewed CRM evidence.

### 7.5 Validation Focus

Relevant CRM evidence may support:

- New customer creation.
- Returning customer recognition.
- Customer identifier preservation.
- Conversation logging.
- Cross-channel customer association.
- Escalation record creation.
- Case management updates.
- Knowledge information availability.

Customer identity continuity does not independently establish that every historical detail was used by the AI when generating a response.

---

## 8. AI Understanding and Escalation

### 8.1 Purpose

This evidence category illustrates the relationship between AI-assisted customer understanding and structured human escalation.

### 8.2 AI Understanding Architecture

```mermaid
flowchart TD
    A["Customer Message"]
    B["Central CRM"]
    C["Customer Context"]
    D["Knowledge Base"]
    E["AI Engine"]
    F["Validated Output"]
    G{"Human Help?"}
    H["AI Response"]
    I["Escalation"]
    J["Case Records"]
    K["Gmail Alerts"]

    A --> B
    B --> C
    C --> E
    D --> E
    E --> F
    F --> G
    G -->|No| H
    G -->|Yes| I
    I --> J
    I --> K
```

The diagram illustrates the logical relationship between customer context, knowledge information, AI-assisted understanding, structured output validation, and applicable escalation processing.

The AI-assisted processing architecture supports routine customer inquiries while identifying scenarios requiring human intervention.

The simplified decision paths do not represent every conditional response, existing escalation acknowledgment, identity review, or exception-handling branch implemented within the original prototype.

Detailed implementation responsibilities are described in the Workflow Guide and Workflow Architecture visual evidence documentation.

### 8.3 AI and Escalation Evidence Register

| Evidence ID | Evidence Description | Proposed Filename | Publication Status |
|---|---|---|---|
| AI-01 | AI understanding and structured output | `01-ai-understanding-output.png` | Pending |
| AI-02 | Human escalation classification | `02-human-escalation-classification.png` | Pending |
| AI-03 | Successful escalation workflow execution | `03-escalation-workflow-execution.png` | Pending |
| AI-04 | Internal Gmail escalation notification | `04-internal-escalation-notification.png` | Pending |

**Planned Evidence Directory:** `07-ai-and-escalation/`

Related architectural evidence is already available in the published Workflow Architecture collection, particularly WF-04 and WF-05.

The dedicated AI and Escalation evidence collection will focus on representative processing outputs, applicable runtime behavior, escalation decisions, and internal notification evidence.

[View Related Workflow Architecture Evidence](./01-workflow-architecture/README.md)

The proposed filenames may be refined following evidence selection and review.

### 8.4 Representative Escalation Scenarios

Controlled development testing included representative scenarios involving:

- Duplicate payment complaints.
- Refund requests.
- Urgent course access concerns.
- Requests requiring human investigation.

The automation supports classification and escalation processing.

It does not independently authorize refunds, modify protected customer accounts, or execute financial transactions.

---

## 9. Human Support Dashboard

### 9.1 Purpose

The Human Support Dashboard provides an operational interface for reviewing and managing customer issues requiring human intervention.

The dashboard extends the system beyond automated message handling by supporting recorded human ownership and case management.

### 9.2 Dashboard Integration Architecture

```mermaid
flowchart LR

    A[Human Support Agent]

    A --> B[Lovable Human Support Dashboard]

    B <--> C[n8n Dashboard API]

    C <--> D[Google Sheets Escalations]

    D --> E[Centralized Operational Records]
```

### 9.3 Dashboard Capabilities

The original prototype supports applicable:

- Escalation case retrieval.
- Individual case review.
- Agent assignment.
- Agent reassignment.
- Case status updates.
- Resolution with notes.
- Case reopening with reasons.
- CRM record updates.

### 9.4 Case Lifecycle

```mermaid
stateDiagram-v2

    [*] --> Open

    Open --> InProgress : Begin handling

    InProgress --> Resolved : Record resolution

    Open --> Resolved : Record resolution

    Resolved --> Open : Reopen with reason
```

This diagram illustrates the principal operational lifecycle.

It does not establish that every invalid status transition is technically prevented.

### 9.5 Dashboard Evidence Register

| Evidence ID | Evidence Description | Proposed Filename | Publication Status |
|---|---|---|---|
| DASH-01 | Dashboard overview | `01-human-support-dashboard-overview.png` | Pending |
| DASH-02 | Individual escalation case | `02-escalation-case-details.png` | Pending |
| DASH-03 | Agent assignment | `03-agent-assignment.png` | Pending |
| DASH-04 | Case status updated to in progress | `04-case-in-progress.png` | Pending |
| DASH-05 | Case resolution with notes | `05-case-resolution.png` | Pending |
| DASH-06 | Case reopening with reason | `06-case-reopening.png` | Pending |

**Planned Evidence Directory:** `08-human-support-dashboard/`

The dedicated Human Support Dashboard evidence collection will document representative human case management activities and observable operational behavior.

The underlying Human Support Dashboard API architecture is already represented by WF-07 in the published Workflow Architecture visual evidence collection.

[View Human Support Dashboard API Workflow Screenshot](./01-workflow-architecture/07-human-support-dashboard-api.png)

[View Complete Workflow Architecture Documentation](./01-workflow-architecture/README.md)

The dashboard evidence register will be updated following review and publication of the dedicated customer support administration screenshots.

### 9.6 Reopening Validation

During controlled testing, reopening an applicable resolved case demonstrated:

- Return of the case status to open.
- Recording of the reopening reason.
- Clearing of the previous resolution timestamp.
- Retention of the existing assigned agent.
- Retention of previous resolution notes.
- Corresponding CRM updates.

These observations describe the demonstrated prototype behavior.

They do not establish a complete immutable case event history.

---

## 10. End-to-End Validation

### 10.1 Purpose

End-to-end visual evidence is intended to illustrate the interaction between customer communication, AI processing, operational records, escalation handling, and human support activities.

### 10.2 Representative Human Escalation Journey

A controlled demonstration involved a fictional customer reporting an urgent course access issue through the NovaMind Academy website chat.

The scenario evaluated the integrated human support lifecycle.

```mermaid
sequenceDiagram

    participant C as Customer
    participant W as Website Chat
    participant CRM as Central CRM
    participant AI as AI Understanding
    participant E as Escalation Handler
    participant G as Gmail
    participant D as Human Support Dashboard
    participant S as Escalation Records

    C->>W: Submit course access issue

    W->>CRM: Submit customer interaction

    CRM->>AI: Provide applicable customer context

    AI->>E: Human support required

    E->>S: Process escalation record

    E->>G: Generate internal notification

    W-->>C: Applicable acknowledgment

    D->>S: Retrieve escalation case through API

    D->>S: Assign support agent

    D->>S: Update case status

    D->>S: Record resolution notes

    D->>S: Reopen case with reason

    S-->>D: Return updated case information
```

The sequence diagram represents the logical demonstration journey rather than exact execution ordering for every internal workflow operation.

### 10.3 End-to-End Evidence Register

| Evidence ID | Evidence Description | Proposed Filename | Publication Status |
|---|---|---|---|
| EVID-01 | Successful integrated workflow execution | `01-integrated-workflow-execution.png` | Pending |
| EVID-02 | Dashboard and CRM synchronization | `02-dashboard-crm-synchronization.png` | Pending |
| EVID-03 | Complete escalation lifecycle evidence | `03-complete-escalation-lifecycle.png` | Pending |

**Planned Evidence Directory:** `09-end-to-end-validation/`

The dedicated End-to-End Validation collection will consolidate representative evidence demonstrating the relationship between customer communication, workflow execution, AI processing, escalation management, human support activities, and CRM synchronization.

Where appropriate, existing published evidence may be referenced rather than duplicated.

The final evidence grouping may contain multiple screenshots supporting an individual evidence identifier.

Publication of individual component screenshots does not independently establish successful completion of the entire integrated operational journey.

## 11. Evidence and Validation Mapping

The following table connects published and planned visual evidence groups with the functional validation references described in the Testing and Validation documentation.

| Validation Reference | Functionality | Relevant Evidence |
|---|---|---|
| VAL-01 | Website live chat | CH-02 |
| VAL-02 | Email intake | CH-03, WF-01 |
| VAL-03 | WhatsApp intake | CH-04, WF-02 |
| VAL-04 | New customer creation | CRM-01 |
| VAL-05 | Returning customer recognition | CRM-01, CRM-05 |
| VAL-06 | Conversation logging | CRM-02 |
| VAL-07 | Cross-channel continuity | CRM-05 |
| VAL-08 | AI-assisted understanding | AI-01 |
| VAL-09 | Knowledge-informed responses | CRM-04, AI-01 |
| VAL-10 | Human escalation classification | AI-02 |
| VAL-11 | Escalation processing | AI-03, CRM-03 |
| VAL-12 | Internal Gmail notifications | AI-04 |
| VAL-13 | Channel-specific response delivery | CH-02, CH-03, CH-04 |
| VAL-14 | Dashboard case retrieval | DASH-01, DASH-02 |
| VAL-15 | Agent assignment | DASH-03 |
| VAL-16 | Case status update | DASH-04 |
| VAL-17 | Case resolution with notes | DASH-05 |
| VAL-18 | Case reopening with reason | DASH-06 |
| VAL-19 | Dashboard and CRM synchronization | EVID-02, EVID-03 |

### 11.1 Evidence Identifier Structure

| Identifier Prefix | Evidence Category |
|---|---|
| WF | Workflow Architecture |
| CH | Customer Communication Channels |
| WEB | Customer-Facing Website Screenshots |
| CHAT | Website Chat Screenshots |
| CRM | CRM and Customer Context |
| AI | AI Understanding and Escalation |
| DASH | Human Support Dashboard |
| EVID | End-to-End Validation |
| VAL | Functional Validation Reference |

WEB and CHAT identifiers provide supplementary screenshot-level references within the broader CH-01 and CH-02 evidence groups.

The original functional validation references are preserved to maintain consistency with the Testing and Validation documentation.

### 11.2 Evidence Publication and Validation

Evidence publication status and functional validation status represent different aspects of the project.

A published workflow screenshot may demonstrate implementation structure without independently demonstrating successful runtime behavior.

A pending screenshot publication does not necessarily indicate that the associated functionality remains unimplemented or untested.

The evidence mapping identifies relevant supporting materials. It does not imply that a single screenshot independently establishes every associated validation outcome.

Refer to the [Testing and Validation documentation](../documentation/testing-and-validation.md) for observed outcomes, validation scope, and applicable limitations.

---

## 12. Screenshot Naming Convention

### 12.1 Naming Standard

Screenshot filenames should use:

- Lowercase letters.
- Descriptive terminology.
- Hyphens between words.
- Sequential numeric prefixes.
- Consistent image extensions.
- No unnecessary spaces or special characters.

### 12.2 Published Filename Examples

The following examples are taken from the published visual evidence collections.

#### Workflow Architecture

- `01-email-intake-workflow.png`
- `03-central-customer-identification-crm.png`
- `03a-customer-identification-and-matching.png`
- `04-ai-understanding-engine.png`
- `05b-escalation-notifications-and-crm-sync.png`
- `06-response-delivery-router.png`
- `07-human-support-dashboard-api.png`

#### Customer-Facing Website

- `01-homepage-and-hero-section.png`
- `02-course-catalogue-and-pricing.png`
- `03-academy-value-and-learning-journey.png`
- `04-frequently-asked-questions.png`
- `05-contact-support-and-footer.png`

#### Website Chat

- `01-customer-identification-form.png`
- `03-human-support-escalation-request.png`
- `04-existing-escalation-acknowledgment.png`
- `06-contextual-course-follow-up.png`
- `08-returning-customer-escalation-follow-up.png`

Supplementary workflow screenshots may use alphabetical suffixes, such as `03a`, `03b`, `06a`, and `06b`, to distinguish detailed views associated with a principal workflow.

Filenames should remain descriptive, consistent, and aligned with their corresponding documentation references.

### 12.3 Image Presentation Standards

Where practical, screenshots should:

- Clearly display the relevant functionality.
- Use readable text.
- Avoid unnecessary browser interface elements.
- Avoid excessive empty space.
- Preserve meaningful operational context.
- Maintain appropriate image quality.
- Exclude unrelated personal information.
- Use consistent presentation where possible.

---

## 13. Evidence Interpretation

Different evidence types demonstrate different aspects of system behavior.

| Evidence Type | What It Can Support |
|---|---|
| Workflow canvas | Implementation structure |
| Workflow execution | Applicable runtime processing |
| Node output | Information produced by an individual operation |
| Customer-facing response | Observable customer communication |
| CRM record | Recorded operational information |
| Gmail notification | Applicable notification activity |
| Dashboard screenshot | Observable case management behavior |
| Before-and-after comparison | Applicable record changes |
| Demonstration video | Recorded sequence of integrated interactions |

### 13.1 Evidence Chain

```mermaid
flowchart TD

    A[Customer Interaction]

    A --> B[Workflow Execution]

    B --> C[AI or Operational Processing]

    C --> D[Destination System]

    D --> E[Observable Result]

    E --> F[Evidence Review]

    F --> G[Sanitized Portfolio Evidence]
```

### 13.2 Evidence Correlation

Where available, related evidence should be correlated using applicable:

- Customer identifiers.
- Message identifiers.
- Escalation identifiers.
- Communication channels.
- Workflow execution information.
- Timestamps.

Sensitive identifiers should be sanitized consistently when required.

### 13.3 Execution Versus Outcome

Successful workflow execution does not independently establish that every intended downstream business outcome occurred.

For example:

- A successful notification operation does not guarantee agent acknowledgment.
- A generated response does not guarantee customer receipt.
- A resolved case status does not independently establish permanent correction of the underlying issue.
- A matching customer record does not establish verified customer identity.

Visual evidence should therefore be interpreted within the context of the relevant technical documentation.

---

## 14. Security and Privacy

### 14.1 Public Evidence Requirements

All screenshots should be reviewed before publication.

The public repository should not expose:

- API keys.
- Authentication credentials.
- Access tokens.
- Private webhook URLs.
- Internal server addresses.
- Personal email addresses.
- Personal telephone numbers.
- Private spreadsheet identifiers.
- Sensitive execution payloads.
- Unnecessary customer information.
- Private dashboard authentication information.

### 14.2 Screenshot Sanitization Process

```mermaid
flowchart TD

    A[Capture Screenshot]

    A --> B[Review Visible Information]

    B --> C{Sensitive Information Present?}

    C -->|Yes| D[Remove or Permanently Redact]

    D --> E[Review Sanitized Image]

    C -->|No| E

    E --> F{Suitable for Public Publication?}

    F -->|No| D

    F -->|Yes| G[Assign Descriptive Filename]

    G --> H[Upload to Appropriate Directory]

    H --> I[Update Evidence Index]
```

### 14.3 Redaction Principles

Redaction should:

- Permanently obscure sensitive information.
- Preserve relevant technical context.
- Avoid exposing private information through image metadata.
- Maintain consistent synthetic identifiers where necessary.
- Avoid misleading modifications to observed system behavior.

Sanitized images should be exported as flattened image files before publication.

### 14.4 Demonstration Data

Synthetic customer information and sanitized operational identifiers should be used wherever practical.

Illustrative data should not be presented as genuine commercial customer records.

### 14.5 Security Limitations

Public repository sanitization reduces unnecessary information disclosure.

It does not independently establish complete application security or production security certification.

---

## 15. Evidence Limitations

The visual evidence relates to controlled development and functional testing.

It should not be interpreted as establishing:

- Guaranteed production reliability.
- Universal communication channel availability.
- Guaranteed AI classification accuracy.
- Complete security certification.
- Comprehensive automated regression coverage.
- Production-scale performance.
- Enterprise-level concurrent request handling.
- Guaranteed customer issue resolution.
- Independently measured business performance improvements.

The public workflow exports also require environment-specific configuration before execution.

Successful testing of the original configured environment does not independently establish deployment reproducibility of the complete sanitized repository.

---

## 16. Demonstration Video

A project demonstration video is intended to complement the technical documentation and screenshot evidence.

The demonstration covers applicable aspects of:

- The NovaMind Academy customer-facing website.
- Multi-channel customer communication.
- n8n workflow architecture.
- Centralized CRM operations.
- AI-assisted customer understanding.
- Human escalation processing.
- Internal support notifications.
- Human Support Dashboard operations.
- Agent assignment.
- Case status management.
- Resolution documentation.
- Case reopening.
- Dashboard and CRM synchronization.

**Publication Status:** Pending final privacy review and video publication.

The demonstration video link will be added after the reviewed video becomes publicly available.

---

## 17. Related Documentation

| Document | Description |
|---|---|
| [Project README](../README.md) | Project overview and principal capabilities |
| [System Architecture](../documentation/system-architecture.md) | Integrated system architecture |
| [Workflow Guide](../documentation/workflow-guide.md) | Workflow implementation and responsibilities |
| [Setup Guide](../documentation/setup-guide.md) | Environment and configuration guidance |
| [CRM Data Model](../documentation/crm-data-model.md) | Centralized operational data architecture |
| [Human Escalation Lifecycle](../documentation/escalation-lifecycle.md) | Human escalation and case management |
| [Testing and Validation](../documentation/testing-and-validation.md) | Controlled functional and end-to-end testing |
| [Workflow Exports](../workflows/) | Sanitized n8n workflow implementations |

Additional security and privacy documentation is planned.

---

## 18. About the Developer

### Olubunmi Akinola

**Operations, CRM & AI Workflow Automation Specialist**

**Customer Success and Support Systems**

Focused on designing structured operational systems that connect people, processes, customer information, automation, and artificial intelligence.

Areas of professional interest include:

- Business operations.
- Customer success.
- Customer support automation.
- CRM architecture.
- AI workflow automation.
- Process improvement.
- Multi-channel customer communication.
- Human-in-the-loop system design.
- Operational visibility.
- Business process integration.

### Project Acknowledgment

This project was developed as part of the **BigBrain n8n Internship**, providing practical experience in workflow automation, AI integration, CRM architecture, API integration, troubleshooting, technical documentation, and human-centered operational system design.

---

## Closing Statement

The NovaMind Academy visual evidence collection is intended to demonstrate the relationship between technical implementation and practical customer support operations.

The architecture illustrates how AI-assisted automation can support routine customer interactions while preserving human judgment, ownership, and accountability for issues requiring human intervention.

---

**NovaMind Academy — AI-Powered Multi-Channel Customer Support & Human Escalation System**

*Connecting automation, customer intelligence, operational visibility, and human support.*

---

[Return to Project README](../README.md)
