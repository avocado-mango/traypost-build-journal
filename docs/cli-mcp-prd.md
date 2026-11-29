# PRD: CLI and MCP mailbox pairing and npm distribution

*Public requirements and engineering snapshot · November 30, 2026. This document consolidates the mailbox-pairing scope from the [onboarding epic](https://app.notion.com/p/4260d9da6c7e8177b043e9bf3f644de1) and [implementation record](https://app.notion.com/p/4270d9da6c7e80919ae0eaeabb11807e). The Notion pages may require access. See the [development log](../journal/development-log.md) for recorded evidence.*

## Problem and outcome

A person already using an agent should be able to identify their approved TrayPost mailbox from a compatible local interface without placing a private token in chat. A command-line helper supports an owner-controlled approval flow; a local MCP server makes the approved lookup available as a tool in a compatible desktop client.

**Scope:** Pairing authorizes mailbox identification. It does not grant an agent permission to execute email tasks or send private replies. Those capabilities have separate requirements and acceptance tests.

## Users and flow

1. An owner with a ready mailbox chooses an agent interface and, where needed, an operating system.
2. The client creates a private credential in an OS-backed credential store and shows only its public approval code.
3. The owner signs in to the TrayPost dashboard, checks and approves the code.
4. The same client uses its stored credential to request the mailbox address. The owner compares the result with the dashboard.
5. A new client session can repeat the lookup without reapproval; disconnecting the pairing prevents later lookups with that credential.

The CLI and MCP server are separately published npm packages. Both can be installed by name without access to the private application repository. A package release does not itself grant mailbox access; the owner still approves each pairing.

A standalone terminal lookup verifies that the helper works in that terminal. It does not establish that a sandboxed chat can access the same credential or invoke the lookup. When the client lacks a trusted local command environment, a persistent private store, or a supported MCP transport, it must explain the limitation instead of claiming a connection.

## Functional requirements

### Command-line setup

- Provide client-specific approval and identification operations. Retain the credential across sessions in the current user's macOS Keychain, Windows Credential Manager, or Linux Secret Service; Linux requires an unlocked service and a D-Bus user session.
- Generate a cryptographically random private token locally. Derive the public approval code from its SHA-256 digest. Keep the token out of chat, command arguments, project files and logs; do not fall back to a credential file.
- Send the authenticated lookup over HTTPS to the configured TrayPost origin without following redirects. Report missing approval or revoked access, temporary service errors, and credential-store failures clearly.
- Keep the approved mailbox and user confirmation separate from the approval code. Each interface can be disconnected independently.

### MCP integration

- Expose a narrowly scoped, read-only `identify_mailbox` tool through a private local stdio MCP server. Return the public approval code, lookup status, and approved mailbox when available; keep the private credential and authorization header out of model-visible output.
- Keep credential access separate from HTTP transport, response validation and MCP handling. Package the server and credential bridge for a compatible client. Client support for local plugins and server environment configuration must be verified, not assumed.
- On Windows and Linux, the MCP server must use the Python environment and OS user session containing the approved credential. No file-backed fallback is permitted.

### npm distribution and release

- Publish a versioned, publicly installable CLI package with a `traypost` executable, documented Node and Python prerequisites, and only the files needed for setup and mailbox lookup. Verify the packed artifact by installing it in a clean environment without the private repository.
- Provide a separately versioned, publicly installable MCP package or equivalent npm-distributed server with its entry point and credential bridge included. Document client configuration and supported transports; verify that the installed artifact starts and exposes only the intended mailbox tool.
- Before declaring either release available, confirm the exact package name and version on the public npm registry, test installation from that registry and perform the relevant approval, fresh-session lookup and revocation checks. Record release and artifact identity. Keep credentials and private repository material out of package contents.
- Make publishing and any npm account approval explicit release steps. Update setup prompts to reference a verified public version only after registry installation succeeds. Track CLI and MCP publication independently.

### Setup experience and future CLI work

- Offer a landing-page setup prompt tailored to the selected agent and operating system. Explain prerequisites, owner approval, and address verification. ChatGPT instructions may include the local MCP plugin where the client supports it.
- Keep retrieval administration separate from mailbox pairing. A retrieval API and proposed CLI command map are documented; retrieval-management commands are **future interface proposals**, not an implemented general-purpose TrayPost CLI.

## Acceptance criteria

For each qualified client and platform:

- Before approval, lookup returns 401. After owner approval, it returns 200 with the expected mailbox.
- A fresh client session reuses the stored credential. Disconnecting the interface causes the same credential to return 401.
- Secrets are absent from model-visible output and test evidence. Invalid responses, store failures, unavailable client capabilities, and redirects fail safely.
- A clean public-registry install of each released package works without the private source repository. The installed CLI and MCP entry points pass their applicable pairing checks; package contents exclude credentials and unrelated private files.
- The user can distinguish mailbox identification from agent execution and delivery. A client without access to the host credential store is not reported as connected merely because a separate terminal lookup worked.

## Recorded evidence and remaining work

- [PR #34](https://github.com/avocado-mango/traypost/pull/34) merged the persistent helper and private MCP plugin. The original controlled macOS walkthrough passed approval, fresh-session identification and revocation for ChatGPT Desktop, Claude Code and Cursor. ChatGPT's post-disconnect check used a fresh local Codex session with the same fingerprint. The subsequent refactor passed build, type, pairing and schema checks; the full three-client walkthrough was not repeated on that refactored commit.
- [PR #51](https://github.com/avocado-mango/traypost/pull/51) merged platform-specific setup prompts and credential-store support. TypeScript, four pairing tests, the MCP bundle build, and mobile layout checks passed locally. Native Windows and Linux credential access still needs end-to-end verification.
- The CLI [`@alexnpm2372/traypost-cli@0.1.0`](https://www.npmjs.com/package/@alexnpm2372/traypost-cli) is public. Installation by package name succeeded with a fresh npm cache and `traypost --help` ran. The production setup prompt and guide were updated to use the package-name installation. This check did not exercise mailbox pairing.
- The MCP server [`@alexnpm2372/traypost-mailbox-mcp@0.1.0`](https://www.npmjs.com/package/@alexnpm2372/traypost-mailbox-mcp) is public. A fresh-cache install by name with empty npm credentials succeeded; the installed `traypost-mcp` completed the MCP handshake and advertised `identify_mailbox`. This establishes installation and tool discovery, not a completed live mailbox pairing. The updated product setup prompt and guide are committed; their deployment was blocked by Vercel's daily deployment limit at the last check.
- A reported Claude session running in a Linux VM could not access the host macOS Keychain or an unconnected repository. The setup guidance was later deployed, but running the helper in a separate host terminal still does not connect that sandboxed chat.
- The [consolidated task record](https://app.notion.com/p/4270d9da6c7e80919ae0eaeabb11807e) tracks broader execution and delivery work separately. The [retrieval PRD](agent-retrieval-prd.md) covers retrieval policy and release gates.
