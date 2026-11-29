# Building retrieval for an email agent

*November 30, 2026 · Work in progress; staging results are not a production release.*

I want to delegate from an inbox without asking an agent to search everything I can access or accept an answer simply because it sounds convincing. That led me to three connected problems: manage the context sent to the model, check whether evidence supports an answer, and prevent information from crossing an authorization boundary.

## What I studied

Google's November 24 [Agent Retrieval announcement](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/) describes managed file ingestion and SearchDocuments, which returns passages with source page ranges or video timestamps. It made provenance a first-class design concern: if an agent uses a passage, I should be able to find the original material and check what it actually says.

Amazon Bedrock's [agentic retrieval configuration](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_AgenticRetrieveConfiguration.html) exposes choices such as retrieval iteration limits and reranking model configuration. Its [knowledge base retrieval reference](https://github.com/aws/agent-toolkit-for-aws/blob/main/plugins/aws-core/skills/amazon-bedrock/references/knowledge-bases-retrieval.md) also discusses retrieval options and filtering. I took the broader lesson that retrieval should be configurable, with explicit bounds and a measurable precision–recall tradeoff.

These were design references, not a claim that TrayPost uses Google's managed ingestion or Amazon Bedrock's retrieval API. TrayPost's implementation and tests described below are its own.

## 1. Context management: give a run the right evidence

A workspace admin can configure collections, grants and passage limits. Members can maintain private retrieval profiles, choose a default per workspace, and select a scope and a Precision or Recall preset. The interface shows both a requested limit and the effective limit after workspace policy applies. Versioned connector and ranker definitions share configuration schemas between forms and server validation; this lets an admin add another configured collection without a code deployment.

When a run is queued, it pins its profile revision, scope, eligible collections, passage cap and execution target. A later profile edit cannot expand that run's original scope. Revocations and tighter limits still apply at execution. Both the standard and connected-provider workers use a shared retrieval path, reserve room for the triggering email, deduplicate authorized passages, and enforce configurable input bounds.

On staging, signed-in admin and member checks covered private profiles, independent defaults, grants and revocation. For both worker roles, synthetic tests checked visible thread messages and granted collection passages, and six revocation scenarios made zero provider-adapter calls. A separate quota test used concurrent database sessions: runs competing for the final workspace allowance did not both consume it. Retries reused a run's reservation, and quota-exhausted runs made zero adapter calls.

## 2. Hallucination prevention: make claims inspectable

A citation should identify the source revision and passage range, not just point to something on the same topic. I added server-side verification in the Phase 4 work in progress. A staging test used two authorized passages: one said the budget was approved; the other said it was on tomorrow's agenda. The supporting passage passed, while swapping in the agenda passage was rejected. The original revision and range remained resolvable after a newer revision was indexed.

Both worker roles passed ten synthetic citation scenarios on staging. The check is deliberately extractive and can reject unsupported paraphrases; it does not prove that all generated answers are true or eliminate hallucinations. The citation code was uncommitted at the time of this entry. Source-type coverage, real provider behavior, and the full release evaluation remain open.

## 3. Leakage prevention: recheck access at the boundary

A mailbox belongs to a workspace. Signed inbound mail is resolved against the receiving workspace and the sender's active membership. A run's initially permitted scope is an upper bound, not a permanent authorization: both workers recheck access before submission. Citation opening also rechecks current viewer access; in staging, revoking passage or collection access after completion returned no citation rows.

Phase 2 staging tests denied swapped cross-workspace execution tokens and a mismatched delivery grant. Revoking membership stopped execution or a queued send. Personal and company test emails produced private replies to the verified sender as sole recipient. The test used live mail transport but locally invoked workers, a harness-created intake event, and deterministic model output; it did not verify deployed webhook routing or hosted model availability.

This is access control, not a claim that the model never receives personal information. The retrieval PRD allows names and email addresses present in authorized email subject or body text to reach the model while excluding extra routing fields and provider metadata. The consolidated general-availability plan proposes removing email addresses from agent-visible input for its future Claude flow. These are scoped requirements whose relationship still needs clarification before making a general privacy promise.

## What remains

- Complete and review Phase 4, including citation verification, warm-cache and source-type coverage, access checks through delivery, representative load, and an email-only fallback with expanded retrieval disabled.
- Evaluate Precision and Recall on the same versioned, labeled queries, permissions and input budget. The PRD's release targets are at least 90% precision and 60% recall for Precision, and at least 85% recall and 65% precision for Recall. Either preset returning an unauthorized passage blocks release. These are targets, not measured results.
- Validate the revised email-body preservation behavior through the documented hosted staging gate. The earlier hosted private-reply rehearsal used the previous redaction behavior.
- Complete the general-availability path: continuously operated workers, ordinary-subject prompts, private delivery across retries, and two-owner production acceptance. A controlled single-owner Claude reply and retry are evidence of a pilot, not broad availability.
- Rehearse selective recovery from shared tables, and complete account-deletion and provider-cleanup verification before making recovery or deletion guarantees.

The [retrieval PRD](https://app.notion.com/p/4250d9da6c7e80c9aa94eea4683238bd) and [consolidated remaining-tasks record](https://app.notion.com/p/4270d9da6c7e80919ae0eaeabb11807e) contain the full acceptance criteria and operational follow-up. Access to those working documents may be restricted. This case study summarizes the evidence available on November 30 in Korea time.
