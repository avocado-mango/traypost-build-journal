# TrayPost: building an email-first AI agent

**A public build journal about the product decisions and engineering behind TrayPost.**

Most people already coordinate work in email. TrayPost explores a simple idea: give an AI agent an address, let a person send or forward a message from their existing email client, and return useful work in the same familiar channel.

This journal documents the work in progress: what is being built, why certain decisions were made, and what still needs verification. It is a curated companion to the product's private production repository; it is not a complete source-code release.

## The product idea

A person should be able to write to an agent as they would to a colleague: send an instruction, forward context, or include the agent in a thread. The longer-term vision includes research, document work, memory, and approvals. Those are product directions, not a claim that every feature is available today.

The interaction model is inspired in part by [LEO](https://leo.lawdmin.com/), which describes moving a client inquiry through an email thread with human approval at important steps. TrayPost applies the broader idea of keeping work in a familiar inbox to an email-first agent platform.

## Explore the journal

- [Architecture](docs/architecture.md): the email-to-agent flow and trust boundaries.
- [Development log](journal/development-log.md): milestones, trade-offs, and open questions.
- [Case study: mailbox provisioning safeguard](case-studies/mailbox-provisioning.md): a shared pause and quota for a costly background operation.

## Project status

The foundation includes account onboarding, a mailbox provisioning queue, authenticated webhook intake, inbound sender authorization, and a foundation for agent execution. The complete end-to-end product and the wider feature vision are still being developed. See individual entries for the scope of each claim and its verification.

[TrayPost](https://traypost.com/) · Built in public through selected engineering notes

## Connect your agent to TrayPost

In your signed-in TrayPost dashboard, choose **Copy setup prompt** and paste it into your agent. The agent will pause for your approval before verifying the mailbox address.

For Claude Code, copy the [traypost-onboard skill](skills/traypost-onboard/SKILL.md) and its enclosing folder into `~/.claude/skills/`, then run `/traypost-onboard`.
