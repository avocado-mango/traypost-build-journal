# TrayPost

TrayPost gives an AI agent an email address. The goal is to let people delegate work by sending or forwarding a message from the inbox they already use.

Today, you can connect a compatible agent interface to a ready TrayPost mailbox and verify its address. Your approval lets that interface identify the mailbox. Running tasks by email and delivering results are separate capabilities.

## Why email?

A forwarded thread can carry both an instruction and the context behind it. Email is a familiar interface for most workers. AI adoption rendered easy as sending an email. 

## Connect your agent

1. Sign in to the [TrayPost dashboard](https://traypost.vercel.app/account#interface-setup). If your mailbox is still being provisioned, wait until it is ready.
2. Choose **Copy setup prompt** and paste it into your agent. The agent needs a private credential store and an HTTPS request tool that can use the stored token without exposing it or following redirects.
3. Review the public approval code from your agent and approve mailbox identification in the dashboard. Your agent will show the address it verified. Confirm that it matches your mailbox.

### Install the CLI and MCP server

The [CLI](https://www.npmjs.com/package/@alexnpm2372/traypost-cli) and [MCP server](https://www.npmjs.com/package/@alexnpm2372/traypost-mailbox-mcp) are public npm packages. Install them on the computer where your compatible local agent host can access your credential store:

```sh
npm install -g @alexnpm2372/traypost-cli
npm install -g @alexnpm2372/traypost-mailbox-mcp
```

The CLI requires Node.js 22+ and Python 3.9+ with venv; Windows also needs the Python `py` launcher. Run `traypost setup`, then `traypost claude approval` (or use `cursor` or `chatgpt`) and approve the public code in your dashboard. Run `traypost claude identify` with the same client name and confirm the returned address.

To make lookup available to a compatible local MCP host, run `traypost-mcp config claude` (substitute your selected client), add the printed server entry to that host's configuration, reload its tools, and ask it to call `identify_mailbox`. The host must access the same OS credential store and user session. Installing a package or running a separate terminal lookup does not by itself connect a sandboxed chat. These tools identify an approved mailbox; execution and delivery are separate.

### Using Claude Code

First check that your Claude Code environment has both tools described above. The skill supplies pairing instructions. Credential storage and authenticated requests come from your environment.

Copy the [traypost-onboard folder](skills/traypost-onboard) into `~/.claude/skills/` so the installed file is `~/.claude/skills/traypost-onboard/SKILL.md`. Run `/traypost-onboard` and provide the setup prompt from your dashboard. Seeing the slash command confirms installation. Seeing your approved address confirms pairing.

## Build journal

- [How TrayPost limits mailbox provisioning across workers](case-studies/mailbox-provisioning.md) explains the decision to put a shared quota and pause control around mailbox creation.
- [Designing agentic workflows: context, evidence, and access](case-studies/authorized-retrieval.md) follows the design of bounded context, inspectable evidence, and workspace access controls.
- [CLI and MCP mailbox pairing PRD](docs/cli-mcp-prd.md) describes interface setup, approval, verification, and remaining platform checks.
- [Agent Retrieval PRD](docs/agent-retrieval-prd.md) records the product requirements and release criteria separately from the case study.
- [Architecture diagram](docs/architecture.md) traces a message through the system and shows where it crosses trust boundaries.
- [Development log](journal/development-log.md) records milestones and open verification questions.

The idea draws on LEO, where a lawyer can move a client inquiry through an email thread and approve key steps along the way. [LEO](https://leo.lawdmin.com/)
