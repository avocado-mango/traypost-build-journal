# Development log

A selective record of product and engineering work. Dates describe when the work was reviewed or completed, not necessarily the first time a feature was conceived.

## November 30, 2026 · Connecting agent interfaces with CLI, MCP, and npm

**Goal:** Let someone identify their approved TrayPost mailbox from an existing agent interface, while keeping the private pairing credential outside chat. Mailbox identification is a separate capability from running email tasks or sending replies.

**Engineering:** I built a client-specific command-line helper that stores a private credential in the operating system's credential store, derives a public approval code, and looks up the mailbox after the owner approves that code. A private local MCP server exposes the same narrow lookup to a compatible desktop client. The design separates credential access from the HTTPS request and MCP response, disables redirects, and avoids a file-backed credential fallback.

I added landing-page setup prompts for Claude, ChatGPT and Cursor across macOS, Windows and Linux. The ChatGPT prompt includes instructions for the local MCP plugin when the client supports it. A sandboxed chat still needs access to a compatible tool and credential store: running the helper in a separate terminal does not by itself connect that chat.

**npm distribution:** I packaged the mailbox helper as `@alexnpm2372/traypost-cli@0.1.0` with a `traypost` executable so users can install it without access to the private repository. The [npm registry tarball](https://registry.npmjs.org/@alexnpm2372/traypost-cli/-/traypost-cli-0.1.0.tgz) is publicly available. A fresh-cache install from its URL succeeded without the private repository or user npm configuration, and `traypost --help` ran; the production setup prompt was updated to use that URL. Package-name lookup still returned 404 at the last completed check and is being addressed. The install check did not exercise mailbox pairing. A separately installable npm distribution for the MCP server remains a planned requirement, not a verified release.

**Verification:** The original controlled macOS walkthrough passed approval, fresh-session lookup and revocation for the three tested client configurations. ChatGPT's post-disconnect check used a fresh local Codex session with the same fingerprint. The subsequent refactor passed local build, type, pairing and schema checks, but its full three-client live walkthrough was not repeated. Platform-specific setup passed local pairing and bundle tests; native Windows and Linux credential-store flows remain unverified end to end.

The retrieval API guide also documents a command map for a **future** retrieval CLI; those commands are not implemented by the mailbox helper. [Read the separate CLI and MCP PRD](../docs/cli-mcp-prd.md).

## November 30, 2026 · Designing retrieval around context, evidence, and access

I studied Google's recent Agent Retrieval release and Amazon Bedrock's retrieval controls while designing TrayPost's own retrieval system. The questions were practical: what context should a run receive, how can a reader inspect support for a claim, and how do I keep evidence inside the right workspace?

**Implemented and verified:** Workspace-scoped email execution and private delivery passed a controlled staging rehearsal. Retrieval profiles, collection grants, limits and pinned queue-time policies were merged after staging checks. In Phase 4 staging tests, both workers excluded unauthorized passages, stopped before provider submission after revocation, and reused quota reservations across retries.

**In progress:** Citation verification passed synthetic staging scenarios, including rejection of a swapped citation and denial after access was revoked. Those citation changes were subsequently committed on the Phase 4 branch; the phase remains in progress. Preset quality benchmarks, broader citation and load coverage, hosted worker verification and the general-availability email flow remain open.

These results do not establish a production-ready end-to-end retrieval service. [Read the retrieval case study](../case-studies/authorized-retrieval.md) for the design, source material, evidence and limitations.

## November 29, 2026 · From an existing agent to a first private Gmail reply

### Goal

I want someone who already uses an agent to get value from it in the inbox where they work. I’ll count activation when a verified owner confirms the first useful, private Gmail reply from the agent they selected.

### Reference

I borrowed the onboarding sequence from Vercel’s walkthrough for connecting provider credentials. I liked being able to test a connection and then inspect which credential served an actual request. I’m applying that idea to TrayPost by asking for evidence that the selected agent answered and that its answer reached the owner. [Vercel walkthrough](https://vercel.com/academy/ai-gateway/bring-your-own-keys)

### User job to be done

> I already use an agent configured for my work. I want to forward a thread from Gmail to that agent and get its answer privately, so I can act on it before deciding what to share with the people on the thread.

### Proposed experience

1. I select my existing hosted agent and test it with a harmless request whose answer I can recognize.
2. I confirm its TrayPost address and see the same agent and address when I return to the dashboard.
3. I send a short test message from Gmail, see which step it has reached, and confirm arrival in my inbox without granting Gmail read access.

### Progress and evidence

I built a dashboard flow that looks up a Claude Managed Agent or Cursor Cloud Agent by ID without sending email content. I also built a setup prompt for pairing a compatible agent interface with a mailbox.

I tested mailbox identification in production before approval, after approval, and after disconnecting. I could retrieve the expected address only while approval was active. I also verified that flow in Codex desktop on macOS with a credential stored in Keychain.

### Acceptance criteria still open

- [ ] I can confirm for each supported provider that the exact agent I selected answered my test message. I still need a supported way to invoke a saved ChatGPT agent and a real-account execution test for Claude and Cursor.
- [ ] I receive exactly one answer from the assigned address, including after a delivery retry. I can verify that the original sender and other thread participants receive no copy.
- [ ] I can resume setup after a refresh, recover from expired credentials or failed delivery, and revoke access before pending work uses an old connection.

### Success measures

I’ll measure the share of verified users who start connecting an agent and then confirm their first private reply. I’ll also measure elapsed time from starting setup to that confirmation and report both measures by provider.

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
