# PRD-2: Agent Retrieval

*Public requirements snapshot · November 30, 2026. This page summarizes the [working Notion PRD](https://app.notion.com/p/4250d9da6c7e80c9aa94eea4683238bd); it is not a claim that every requirement is implemented or released. See the [case study](../case-studies/authorized-retrieval.md) for implementation evidence.*

## Objective

Let members control the context their agents retrieve while preserving workspace and source permissions. Provide inspectable evidence for retrieval-based claims, and evaluate the quality of retrieval before a company pilot.

## Users and responsibilities

- **Platform operators** register reviewed, versioned connectors and rankers with typed settings and runtime validation; set deployment ceilings and allowed model destinations.
- **Workspace admins** configure sources, collection grants, limits and starter profiles, and inspect aggregate usage. Private member profiles and results require separate authorization.
- **Members** select the current email, its visible thread, or permitted company sources; choose a Precision or Recall preset and ranking strategy; and set a default per workspace. The interface shows requested and effective limits.

## Requirements

### Context management

- Pin workspace, actor, profile revision, source scopes and model destination at run creation. Later edits must not broaden a queued run; current revocations and tighter limits still apply.
- Share retrieval across standard and connected workers. Preserve the triggering message, rank and deduplicate authorized evidence, and bound query size, passage count and input budget.
- Apply workspace quotas atomically. A retry of the same run must not incur a second usage charge.

### Claim support and provenance

- Keep the source identity, immutable revision and passage locator on the server. Submit an authorized excerpt and opaque passage ID to the model; preserve the source mapping through ranking, deduplication and trimming.
- Each retrieval-based claim must cite the exact passage or passages that support it. A citation that resolves to an unrelated or merely topical passage must fail claim-support verification.
- Recheck current membership and source access when a citation is opened. Revoked or cross-workspace access must reveal no source content or links.

### Leakage prevention

- Bind each mailbox to one workspace. Authenticate the signed command and resolve the sender's active membership before expanding context.
- Intersect the member's selected scope with current workspace grants and upstream permissions, including per-message visibility in shared threads. Recheck authorization before retrieval, model submission and private delivery.
- The retrieval PRD permits names and addresses in authorized email subject and body text in prompts, while excluding extra mailbox routing fields and provider metadata. A separate general-availability Claude plan proposes removing email addresses from agent-visible content; the relationship between those scopes needs resolution.

## Evaluation and release gates

Both presets must be evaluated on the same versioned, labeled queries, corpus revision, permissions and input budget. Score the final deduplicated passages submitted to the model, average precision and recall across answerable queries, and separately report behavior when no authorized passage is relevant.

| Preset | Minimum precision | Minimum recall |
| --- | ---: | ---: |
| Precision | 90% | 60% |
| Recall | 65% | 85% |

Any unauthorized passage blocks release. Publish both scores, effective settings, average passage count and evaluation-set version. Differences of less than five percentage points on a preset's primary metric are diagnostic, not a separate release gate. These figures are **requirements**, not measured results.

Before promotion, test both workers, warm-cache authorization, concurrent quota boundaries, retries, revocation between queueing and submission, citation resolution and claim support. Trace claims to original source ranges for each enabled source type, test revocation through delivery, measure representative load, and verify email-only execution with expanded retrieval disabled.

Phase 5 opens the first company pilot only after the preceding gates and preset evaluation pass. Selective recovery from shared tables requires a separate staging drill before a per-workspace recovery commitment is offered.

## Recorded progress

Workspace tenancy and private delivery passed the documented staging rehearsal. Retrieval profiles, grants and queued-run policies were merged after staging checks. Authorized passage retrieval, atomic quota and citation checks have passed synthetic staging scenarios on the Phase 4 branch; Phase 4 and its release gates remain in progress. Hosted provider delivery, production readiness and benchmark scores are not established by those tests.

The [consolidated remaining-tasks record](https://app.notion.com/p/4270d9da6c7e80919ae0eaeabb11807e) separately tracks the controlled private-reply pilot, general availability, account deletion and operational follow-up. Both Notion working sources may require access.
