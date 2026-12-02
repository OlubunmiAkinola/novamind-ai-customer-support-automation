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
| WF-03 | Central Customer Identification and CRM | Pending upload |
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


## Related Documentation

- [System Architecture](../../documentation/system-architecture.md)
- [Workflow Guide](../../documentation/workflow-guide.md)
- [Testing and Validation](../../documentation/testing-and-validation.md)
- [Workflow Exports](../../workflows/)

---

[Return to Screenshots and Visual Evidence](../README.md)

[Return to Project README](../../README.md)
