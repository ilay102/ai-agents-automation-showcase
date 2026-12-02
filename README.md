# Autonomous AI Agents and Automation

Selected private projects explore document intake, human review, and task automation. This showcase presents their architecture without publishing customer records, credentials, operational endpoints, or private source code.

## Selected work

- **ReconBot IL:** A pre accounting workflow that ingests documents, uses OCR and structured extraction, reconciles transactions, and routes uncertain cases to an accountant review interface. The local project contains a regression harness and import bundle generation.
- **Appointment assistant:** A Hebrew language WhatsApp scheduling prototype with tool calls, booking confirmation, slot checks, and a mock calendar view.

## Workflow

```mermaid
flowchart LR
  A[Message or document] --> B[Input validation]
  B --> C[Extraction or intent classification]
  C --> D[Structured decision]
  D --> E{Confidence and policy checks}
  E -- Review needed --> F[Human review]
  E -- Clear --> G[Authorized action]
  F --> G
  G --> H[Audit record and follow up]
```

## Engineering challenges

- Normalizing noisy documents and messages into typed fields before any downstream action.
- Handling duplicate intake, ambiguous matches, and inconsistent source data.
- Keeping financial exceptions and uncertain bookings visible to a human reviewer.
- Confirming an appointment before committing it and rejecting conflicting time slots.

## Sanitized execution flow

```text
An example user sends a receipt image.
The intake stage checks readability and extracts non-identifying fields.
The reconciliation stage compares the extracted amount with a sample statement.
An uncertain match is sent to a reviewer; the action and decision are logged.
```

Public showcase repository. Source code is maintained privately.

