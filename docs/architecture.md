# Architecture: an agent behind an email address

This diagram is a simplified view of the intended product flow and its current foundation. It omits production identifiers, secrets, internal addresses, and operational details.

```mermaid
flowchart LR
    Person[Person in an email client] -->|Send or forward| Mail[Agent mailbox]
    Mail -->|Provider notification| Intake[Verify webhook and record event]
    Intake --> Direction[Classify direction]
    Direction --> Auth[Verify sender and ownership]
    Auth --> Runs[Queue agent run]
    Runs --> Policy[Pin workspace and retrieval policy]
    Policy --> Access[Recheck membership and source access]
    Access --> Evidence[Bound and prepare authorized evidence]
    Evidence --> Work[Agent execution]
    Evidence -.-> Citations[Verify citation and viewer access]
    Work -.->|Planned delivery| Reply[Reply to the person]
    Reply -.-> Person

    Account[Account onboarding] --> Reservation[Reserve agent address]
    Reservation --> Gate[Shared provisioning gate]
    Gate -->|When enabled and under quota| Provisioner[Mailbox provisioner]
    Provisioner --> Mail
    Store[(Durable state)] --- Intake
    Store --- Runs
    Store --- Gate
```

Solid lines illustrate foundation components represented in the implementation. The dashed reply path is an intended flow; the diagram does not assert that the entire email-to-reply experience is production-ready. Retrieval policy and workspace controls are represented in merged code. Authorized passage retrieval and citation verification have staging evidence, but Phase 4 is still in progress and citation verification was subsequently committed on the Phase 4 branch.

## Design choices

- **Email as interface.** Familiar messages provide an asynchronous way to give instructions and supply context. A dashboard supports setup and management.
- **Verify before acting.** A provider notification is not itself permission to act on an email. Intake, direction classification, and sender authorization are separate steps.
- **Durable work.** Queues and leases make background tasks recoverable when a worker restarts. A retry is not proof that a previous provider operation did nothing, so uncertain outcomes require care.
- **Control shared resources.** A database-backed gate gives operators a way to pause mailbox provisioning and cap attempts across workers.
- **Evidence and access.** A run pins its original scope while current grants and tighter limits can restrict it. Citation verification is intended to tie claims to source passages and recheck a viewer's access; tested extractive checks do not guarantee every answer is correct. [Retrieval case study](../case-studies/authorized-retrieval.md).
- **Human control is part of the vision.** Approval points, richer tools, attachments, and memory require further product and security work.

## Boundaries and open work

The source email, forwarded content, and attachments can contain untrusted instructions. Sender verification is only one part of the protection needed before an agent takes action. Production readiness also depends on monitoring, recovery, user-data lifecycle, and testing the full flow with controlled accounts.
