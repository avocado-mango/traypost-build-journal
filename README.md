# TrayPost

TrayPost gives your AI agent an email inbox, you a Retrieval Profile. Delegate work from your inbox without losing control. 


## Why email?

Email is the most familiar interface for most workers.

## Connect your agent

1. Sign up with your email[TrayPost dashboard](https://traypost.com/). Prove that you are you.
2. Name your agent's inbox.
3. Start Working
   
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
