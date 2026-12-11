# Install

The skill is the `copilot-studio-agent-architect` folder. Keep the folder whole: `SKILL.md` loads the files in `references/`, `templates/` and `examples/` when it needs them.

## Claude Code

Personal (all your projects):

```bash
mkdir -p ~/.claude/skills
cp -r copilot-studio-agent-architect ~/.claude/skills/
```

One project only (shared with anyone who clones the repo):

```bash
mkdir -p .claude/skills
cp -r copilot-studio-agent-architect .claude/skills/
```

Start a new session and ask something like "Design a Copilot Studio agent for our IT access requests" or "Review this Copilot Studio agent". Claude loads the skill when the request matches.

## Claude apps (claude.ai, desktop)

1. Zip the folder so that `copilot-studio-agent-architect/SKILL.md` is inside the zip.

   ```bash
   zip -r copilot-studio-agent-architect.zip copilot-studio-agent-architect
   ```

2. In Claude, open Settings, find Skills (under Capabilities in most versions) and upload the zip.
3. Make sure the skill is switched on, then ask a Copilot Studio question in a new chat.

Skills need code execution to be enabled on your plan. If you don't see Skills in settings, check your plan and your organisation's admin settings.

## Other agents

Any agent that supports the open Agent Skills format (a folder with a `SKILL.md` file) can use it. Put the folder wherever that agent looks for skills. If your agent doesn't support skills, paste the contents of `SKILL.md` into its instructions and attach the files in `references/` as context.

## Can I upload it into Copilot Studio itself?

That's a different use. This skill helps you design and review agents; it isn't meant to run inside the agent you build. The Build Packs it writes include `SKILL.md` files for your Copilot Studio agent where the Microsoft Copilot harness needs them, and those you upload in Copilot Studio.

## Web access

The skill works without web access, using facts checked on 11 December 2026 and marking them "check before relying on it". With web access it checks the live Microsoft pages in `references/sources.md` for limits, rates and release status.

## Update

Replace the folder with the new version. Nothing else is stored.
