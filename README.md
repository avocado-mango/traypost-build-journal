# TrayPost: Email-first AI agent

**A public build journal about the product decisions and engineering behind TrayPost.**

Most people already coordinate work in email. TrayPost explores a simple idea: give an AI agent an address, let a person send or forward a message from their existing email client, and return useful work in the same familiar channel.

## The product idea

A person should be able to write to an agent as they would to a colleague: send an instruction, forward context, or include the agent in a thread. The longer-term vision includes research, document work, memory, and approvals. Those are product directions, not a claim that every feature is available today.

The interaction model is inspired in part by [LEO](https://leo.lawdmin.com/), which describes moving a lawyers' client inquiry through an email thread with human approval at important steps. TrayPost applies the broader idea of keeping work in a familiar inbox to an email-first agent platform.


## Connect your agent to TrayPost

In your signed-in TrayPost dashboard, choose **Copy setup prompt** and paste it into your agent. The agent will pause for your approval before verifying the mailbox address.

For Claude Code, copy the [traypost-onboard skill](skills/traypost-onboard/SKILL.md) and its enclosing folder into `~/.claude/skills/`, then run `/traypost-onboard`.
