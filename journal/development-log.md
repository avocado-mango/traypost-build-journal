# Development log

A selective record of product and engineering work. Dates describe when the work was reviewed or completed, not necessarily the first time a feature was conceived.

## 2026-11-28 — Control mailbox provisioning

**Problem:** Automated onboarding could cause many accounts to create external mailbox provisioning work.

**Decision:** Add a database-backed pause and rolling cap shared across workers. Count claims before provider calls, including retries, so interrupted attempts do not escape the budget.

**Verification:** The change passed application and database checks, was merged, and was applied to the live database. The gate was enabled after a read-back check. The worker reported the open gate; a new controlled mailbox reservation remains an open end-to-end check.

[Read the case study](../case-studies/mailbox-provisioning.md).

## 2026-11-28 — Review production readiness

**Context:** TrayPost is a live product intended for real users, so a portfolio view needs to reflect operational responsibility as well as features.

**Findings:** The review examined account onboarding, database access boundaries, webhook intake, background jobs, and deployment practices. It identified provisioning abuse controls, account deletion and retention, and operational monitoring as areas requiring attention.

**Follow-up:** The provisioning safeguard was implemented. Account deletion across database and provider records, alert delivery, and a full recovery exercise remain areas to verify. A review is not a security certification.

## Product direction — Work where people already communicate

The product brief centers on a familiar asynchronous loop: send or forward an email, let an agent work with the supplied context, and receive a response. The longer-term direction includes human approval, useful tools, and protection against untrusted instructions embedded in external content. These are goals; availability will be documented as features are built and verified.
