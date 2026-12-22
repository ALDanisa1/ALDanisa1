# AI-assisted process modelling

**Technical business analysis · Full-stack delivery · Output validation**

A generated process map is only useful if an analyst can check where the steps came from, correct mistakes, and reuse the approved output. I worked on software that puts that review step before the output becomes a process model.

## The review flow

```mermaid
flowchart LR
  A["Source documents"] --> B["Proposed process steps"]
  B --> C["Analyst checks and corrects"]
  C --> D["Approved process model"]
  D --> E["Saved output"]
```

This is a simplified explanatory diagram, not a reproduction of an internal system.

## What I did

- Mapped current and proposed workflows, including responsibility, handoffs and exceptions that the software needed to represent.
- Built React review interfaces and worked on APIs and document integration supporting the modelling workflow.
- In separate batch-generation work, fixed AI response handling in an Azure Function App. I compared the review table with its Excel export and distinguished a display limit from missing output.

**What’s private:** Employer source code, client documents, screenshots and internal identifiers are not included. No production performance or client outcome is claimed here.

[← Back to Anele’s GitHub profile](https://github.com/ALDanisa1)
