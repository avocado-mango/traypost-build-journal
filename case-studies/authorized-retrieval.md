# Designing agentic workflows: context, evidence, and access

*November 30, 2026 · Work in progress; staging results are not a production release.*

An agentic workflow gathers information, reasons over it, and acts or produces an answer. Each step raises three connected questions: what context should the agent receive, what evidence supports its claims, and who is allowed to see the information it uses or produces? I use TrayPost, an email interface for agents, to explore these concerns in a real workflow.

The three pillars are **context management**, **hallucination prevention**, and **leakage prevention**. None is solved by retrieval alone: context needs limits, citations need claim checks, and access must be rechecked as permissions change.

## What I studied

Google's November 24 [Agent Retrieval announcement](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/) describes managed file ingestion and SearchDocuments, which returns passages with document page ranges or video timestamps. It highlighted the value of carrying source locations alongside retrieved evidence so a reader can trace an answer back to its context.

Amazon Bedrock's [agentic retrieval configuration](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_AgenticRetrieveConfiguration.html) exposes settings for retrieval iterations and reranking. Its [knowledge base retrieval reference](https://github.com/aws/agent-toolkit-for-aws/blob/main/plugins/aws-core/skills/amazon-bedrock/references/knowledge-bases-retrieval.md) also discusses retrieval options and filtering. I used these references to think about configurable retrieval, bounded work, and the precision–recall tradeoff.

These are design references, not claims that TrayPost uses Google's managed ingestion or Amazon Bedrock's retrieval API. The implementation below is TrayPost's own. The separate [Agent Retrieval PRD](../docs/agent-retrieval-prd.md) records the product requirements and release criteria.

## Context management: select and bound what enters a run

An agent can be distracted by irrelevant material or lose essential instructions when a context budget fills. A useful workflow needs to preserve the triggering request while choosing relevant evidence within explicit limits.

In TrayPost, workspace admins configure collections, grants and passage limits. Members maintain private retrieval profiles, select a scope and a Precision or Recall preset, and choose a default per workspace. The interface shows the requested passage count and the effective limit after workspace policy applies. Versioned connector and ranker definitions share configuration schemas between forms and server validation; an admin can add another configured collection without a code deployment.

A queued run pins its profile revision, scope, eligible collections, passage cap and execution target. A later edit cannot expand its original scope. Both worker paths use shared retrieval, reserve room for the triggering email, deduplicate authorized passages and enforce configurable input bounds. Workspace quotas are reserved atomically and reused across retries.

**Evidence:** Signed-in staging checks covered profiles, workspace-specific defaults and collection grants. Under both worker roles, synthetic tests checked visible thread messages and granted collection passages. In a separate concurrency test, runs competing for the final workspace quota did not both consume it; retries reused their reservation, and quota-exhausted runs made zero provider-adapter calls. These tests used staging roles and recording adapters, not live provider delivery.

## Hallucination prevention: test the support behind a claim

An agent can produce a fluent answer that its sources do not support. A link to a real document is insufficient if the cited passage says something different. I designed the workflow to preserve an evidence identifier and source location through retrieval, then check claims against their cited passages.

For Phase 4, I added server-side citation verification for both workers. One staging scenario presented two authorized passages: one said the budget was approved; the other said it was on tomorrow's agenda. The supporting passage passed, while swapping in the agenda passage was rejected. The original revision and range remained resolvable after a newer revision was indexed.

**Evidence and limits:** Ten synthetic citation scenarios passed on staging. The verification is deliberately extractive and can reject unsupported paraphrases; it does not prove an answer true or eliminate hallucinations. The citation changes are committed on the Phase 4 branch, which remains in progress. Source-type coverage, live provider behavior, and the full release evaluation remain open.

## Leakage prevention: enforce access throughout the workflow

An agent may encounter material belonging to different people or workspaces. Permissions can also change while a task waits in a queue. Preventing leakage requires checking access when information is retrieved, when it is submitted to the model, when a citation is opened, and when a result is delivered.

TrayPost binds each mailbox to a workspace and resolves signed inbound mail against that workspace and the sender's active membership. A run's pinned scope is an upper bound, not a permanent grant: current revocations and tighter limits still apply before submission. Opening a citation rechecks the viewer's current access.

**Evidence and limits:** In six synthetic staging scenarios, revocation before model submission caused zero provider-adapter calls. Citation tests returned no rows after passage or collection access was revoked. Phase 2 tests denied swapped cross-workspace execution tokens and a mismatched delivery grant; membership revocation stopped execution or a queued send. Personal and company test emails produced private replies to the verified sender as sole recipient. The rehearsal used live mail transport but locally invoked workers, a harness-created intake event, and deterministic model output. It did not verify deployed webhook routing or hosted model availability. A separate citation check immediately before delivery is still being implemented.

Access control is not a promise that personal information never reaches a model. The retrieval PRD permits names and email addresses present in authorized email subject or body text while excluding extra routing fields and provider metadata. The consolidated general-availability plan proposes removing email addresses from agent-visible input for its future Claude flow. The relationship between these scoped requirements still needs clarification before making a general privacy promise.

## What comes next

- Complete Phase 4 review and staging gates, including warm-cache and source-type coverage, citation access through delivery, representative load, and an email-only fallback with expanded retrieval disabled.
- Measure both retrieval presets against the same versioned, labeled queries, permissions and input budget. The [PRD](../docs/agent-retrieval-prd.md) records the thresholds; they are release targets, not achieved scores.
- Validate the revised email-body preservation behavior through the hosted staging gate. The earlier hosted private-reply rehearsal used the previous redaction behavior.
- Complete continuously operated workers, ordinary-subject prompts, retry-safe private delivery and two-owner production acceptance. A controlled single-owner Claude reply and retry demonstrate a pilot, not broad availability.
- Rehearse selective recovery from shared tables and verify account deletion and provider cleanup before offering recovery or deletion guarantees.

The [Agent Retrieval PRD](../docs/agent-retrieval-prd.md) is a separate public requirements snapshot. The original [Notion PRD](https://app.notion.com/p/4250d9da6c7e80c9aa94eea4683238bd) and [consolidated remaining-tasks record](https://app.notion.com/p/4270d9da6c7e80919ae0eaeabb11807e) contain the complete working criteria and may require access. This case study records evidence available on November 30 in Korea time.
