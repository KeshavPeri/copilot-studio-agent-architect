# Copilot Studio Agent Architect

An agent skill that designs Microsoft Copilot Studio agents before anyone opens the portal.

Give it a business process, a rough idea or an agent that isn't working. It returns a **Build Pack**: which runtime to use and why, the instructions and tool descriptions to paste in, the knowledge plan, the security design, a monthly cost estimate, a test set Copilot Studio can import, and the steps to build and go live.

It runs in Claude Code, the Claude apps and any agent that reads `SKILL.md` skills. Product facts are checked against Microsoft's public documentation as of 11 December 2026.

## The problem

Enterprise agents rarely fail because the model is weak. They fail on design decisions made too late or not at all:

- **Wrong runtime.** Copilot Studio now has three harnesses (Standard, Microsoft Copilot and Customer Conversation). They differ in features, channels and billing, and an agent can't move back off the Microsoft Copilot harness.
- **Routing by guesswork.** Instructions are a wish list and tool descriptions are one word long, so the orchestrator calls the wrong tool.
- **Rules that only live in a prompt.** "Never email anyone outside the company" written in the instructions is a hope, not a control.
- **Untested refusals.** Nobody checks what happens when a user asks for a colleague's data or tells the agent to skip an approval.
- **Surprise bills.** Credits are consumed in ways makers don't plan for, especially on the newer harness.

## How it works

The skill picks one of four modes from the request:

| Mode | Input | Output |
|---|---|---|
| Design | A process or idea | A 13-section Build Pack and an importable test set |
| Review | Instructions, tools, settings or a YAML export | A verdict, "contain now" steps for critical issues, a scored audit, fixes written out in full, and tests |
| Migrate | A standard-harness agent | Whether to move to the Microsoft Copilot harness, a component map, blockers and a comparison test set |
| Quick question | "Can Copilot Studio do X?" | A short, dated answer |

In Design mode it works through eleven steps: process capture, fit check, harness choice, a process map that marks every step as a rule, a judgement or a human gate, architecture, paste-ready build content, knowledge, security, cost, evaluation, and go-live.

Three ideas run through every pack:

1. **Instructions guide; platforms enforce.** Anything that must never happen is placed in a workflow, approval, data policy or back-end check, and the pack says where.
2. **Named patterns for the hard parts.** Back ends that only accept a service account, own-record and team-scoped lookups, fixed-recipient messages, approval gates, scheduled back-office runs, hand-offs between harnesses, and trimming MCP servers that expose delete tools.
3. **Every fast-moving fact has a date and a source.** Preview features are marked, limits and rates carry "check before relying on it", and the skill checks live Microsoft pages when it can browse.

## How it was tested

The skill was run blind (fresh agents with no context beyond the skill) on four fictional cases. Each run produced a full output and a critique of the skill:

1. A standard-harness help agent for a finance team.
2. A scheduled agent on the Microsoft Copilot harness that reads supplier contracts and drafts renewal recommendations for approval.
3. A review of a weak HR agent that was leaking employee data and emailing AI-chosen recipients.
4. A manager-facing payroll agent on an on-premises system that only accepts one service account.

Each round found gaps, and they were fixed before release. Examples: binding the requester's identity so the model can't fill it in, the on-premises data gateway, a cost method for the harness with no published rate table, personal data in chat transcripts, and splitting test sets because grading methods apply to the whole set. Credit rates were spot-checked against the live Microsoft Learn page.

## Examples

- [Contract renewals Build Pack](copilot-studio-agent-architect/examples/contract-renewals-build-pack.md): a scheduled agent on the Microsoft Copilot harness, with a JSON output schema, a trimmed MCP tool, hooks, a service identity with compensating controls, and a [34-row test set](copilot-studio-agent-architect/examples/contract-renewals-test-set.csv).
- [HR agent review](copilot-studio-agent-architect/examples/hr-agent-review.md): scores a broken agent at 6 out of 30, lists what to switch off today, rewrites the tools and instructions, and adds a [20-row baseline test set](copilot-studio-agent-architect/examples/hr-agent-baseline-test-set.csv).

Both use fictional companies and made-up data.

## What's inside

```
copilot-studio-agent-architect/
  SKILL.md                                 modes, workflow, rules
  references/
    harness-guide.md                       fit check, choosing a harness, migration
    writing-for-the-orchestrator.md        instructions, descriptions, skills, multi-agent
    tools-knowledge-and-integration.md     connectors, workflows, MCP, knowledge limits, auth
    patterns.md                            reusable designs for the hard parts
    security-and-governance.md             top-10 risks, personal data, zones, ALM, go-live
    cost-model.md                          credit rates and estimation methods
    evaluation.md                          test methods, CSV format, fixtures, method maps
    review-rubric.md                       audit scoring and output template
    whats-changing.md                      recent and upcoming platform changes
    sources.md                             every public source, with the date checked
  templates/build-pack.md                  the output template
  examples/                                two worked examples and their test sets
```

## Install

See [INSTALL.md](INSTALL.md). In short, for Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -r copilot-studio-agent-architect ~/.claude/skills/
```

Then ask, for example, "Design a Copilot Studio agent for our IT access requests" or "Review this Copilot Studio agent".

## Keeping it current

Copilot Studio changes monthly. [`references/sources.md`](copilot-studio-agent-architect/references/sources.md) lists every source with the date it was checked, and [CHANGELOG.md](CHANGELOG.md) records each version.

## Licence and trademarks

All rights reserved; see [LICENSE](LICENSE). This is an independent project built from Microsoft's public documentation and isn't affiliated with Microsoft. Microsoft and Copilot Studio are trademarks of Microsoft Corporation.
