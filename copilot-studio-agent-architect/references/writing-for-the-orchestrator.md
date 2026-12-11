# Writing for the orchestrator

In both modern harnesses a model decides what to do next by reading the agent's instructions and the names and descriptions of everything attached to it. That text is the program. Write it like routing rules, not like marketing.

Sources: Microsoft Learn generative orchestration guidance (updated 4 Nov 2026), multi-agent patterns (4 Nov 2026), skills pages (Nov 2026), Copilot Studio CAT team posts. See `sources.md`.

## What goes where

Ask first: can the agent work this out from the tool and knowledge descriptions alone? If yes, write nothing extra.

| Kind of guidance | Put it in |
|---|---|
| True in every conversation: role, scope, tone, always-on limits | Instructions |
| True only for some tasks: a procedure, checklist, house format, policy steps | A skill (Microsoft Copilot harness) or a topic (standard) |
| How and when to use one specific tool | That tool's description; a skill if the toolset is large or overlapping |
| Facts the agent needs | Knowledge |
| Something that must happen the same way every time | A workflow, agent flow, tool or topic |
| Something that must never happen | A platform control: data policy, workflow approval, backend check, hook plus backend check |
| System behaviour: fallback message, card display, retrieval logic | Topics and settings, not instructions |

## Instructions

Structure them in three parts, in this order:

```
# Constraints
Only help with [scope]. If a request is outside this, say you can't help with it and point to [where to go].
Never [the few hard limits]. 

# Response format
[How to lay out answers for this audience and channel. Tables for comparisons, short paragraphs, cite the source document.]

# Guidance
1. [Steps or hints for the ambiguous cases only, numbered, followed in order.]
```

Rules:

- Keep them short. Microsoft's guidance is "as simple and as short as possible". Long instructions are loaded every turn and make behaviour less predictable.
- Use plain verbs: get, use, check, compare, ask, send.
- Refer to tools and knowledge by exact name. In the standard harness use the `/` reference so the name resolves exactly. A near-miss name hurts routing.
- Don't list the tools or knowledge sources. The agent already sees them.
- Name specific tools when the agent has more than about five.
- Say when not to ask the user a question ("Don't ask for the employee number; get it from /Get user profile").
- Add the out-of-scope guardrail every time.
- Use directive words (must, never, only) for hard rules. "Please try to" reads as optional.
- Give tone guidance only if it differs from polite and professional, which is the default.
- Don't rely on instructions for multi-language support or to override the fallback message; both need settings or topics.
- In the standard harness, if "Allow ungrounded responses" is off, clarifying questions without citations are suppressed. Don't design around them.
- Build them up a block at a time and test after each. If something breaks, remove the last block.
- Generative orchestration without instructions is one of Microsoft's top ten agent security risks. Always write them.

## Names and descriptions

The orchestrator routes on these. Every tool, topic, skill, workflow, knowledge source and connected agent needs:

- **Name:** specific and unique. "Get ticket status from ServiceNow", not "Tickets". Skill names are lowercase letters, numbers and hyphens, not starting or ending with a hyphen.
- **Description:** one to three sentences. What it does, **when to use it**, and **when not to** if it could be confused with something else. Use the words users actually say.
- **Inputs:** each with type, an example, and where the value comes from (ask the user, earlier tool, user profile). Mark which are required.
- **Outputs:** what comes back and what the agent should do with it.
- **Failure:** what the agent should say or do if it fails or returns nothing.

Template:

```
Name: Get ticket status
Description: Looks up one IT service desk ticket and returns its status, assigned team, last update and expected fix date. Use when someone asks where their IT request or incident is, who is working on it, or when it will be fixed. Don't use it to raise a new ticket; use "Raise IT ticket" instead.
Inputs: ticketNumber (text, required, e.g. "INC0042118"; ask the user if not given).
Outputs: status, assignedTeam, lastUpdate, expectedFixDate. Only tickets raised by or for the signed-in user are returned (enforced in the flow, not by the model).
On failure: say the service desk system didn't respond, give the service desk phone line from the knowledge source, don't guess the status.
```

Debug routing with the reasoning or activity view. If something fires too often, its description is too broad. If it never fires, it is too narrow or doesn't match how users phrase things.

## Skills (Microsoft Copilot and Customer Conversation harnesses)

A skill is a `SKILL.md` file: YAML front matter with `name` and `description`, then Markdown instructions. It can be a single `.md` file or a ZIP containing `SKILL.md` plus scripts, templates and reference documents. Only the name and description stay in context until a request matches; then the full instructions load.

Load-time checks that skip a skill: invalid YAML, missing name or description, description too long for the catalogue, duplicate name, file not UTF-8 (save as UTF-8 without BOM), package rejected. Quote description values that contain a colon.

Good uses: a playbook, a standard procedure, a checklist before creating a record, a protocol, a runbook, a reference manual for a data model, a report template.

Rules:

- Write the description as routing metadata: what, when, when not.
- Keep it a guide, not a script. The model still judges how to apply it.
- A skill can tell the agent how to use a tool, but does not give it access. Check every tool it names is attached.
- Add a skill rather than a new agent when the audience and knowledge boundary are the same.
- Review any skill from outside, generated by AI or copied from another environment for prompt injection and tool misuse.
- Skills move with their agent through solutions. Organisation-wide sharing is rolling out (Browse skills, preview; central approval in Agent 365).

Skill template:

```markdown
---
name: access-request-intake
description: "Collects and checks what is needed before an access request for a business application is raised. Use when someone asks for access to an app, a shared mailbox or a SharePoint site. Not for password resets or broken access to something they already have."
---

# Access request intake

1. Ask which application, mailbox or site, and what they need to do there (read, edit, admin).
2. Check the item against the Access catalogue knowledge source. If it isn't listed, say so and offer to raise a general IT ticket with /Raise IT ticket.
3. If the catalogue says the item needs a business reason or a manager's approval, ask for a one-line reason. Don't ask the user who their manager is; the approval flow gets it from their profile.
4. Summarise the request in three lines and ask the user to confirm before calling /Raise access request.
5. Return the request number and the expected turnaround from the Access catalogue.
```

## Topics (standard harness)

- One clear purpose per topic, no overlaps.
- With generative orchestration, the topic's description matters more than trigger phrases. Still add trigger phrases if classic orchestration might be used.
- Use topic inputs and outputs so the orchestrator can fill slots and chain steps. Don't ask for something a previous step returned.
- Use entities and slot filling for structured data; custom entities (closed list, RegEx) when built-in ones confuse terms.
- Use a manually authored response topic, not instructions, to block a subject reliably.
- Edit the fallback in the Fallback system topic.

## Multi-agent

Start with one agent. Split only when a part has its own tools and knowledge, needs different permissions, or is reused by several agents. Every extra agent adds delay and maintenance.

- **Child (inline) agent:** small focused sub-routine inside the same agent; shares context. Use for simple subtasks.
- **Connected agent:** separate agent with its own tools, knowledge and orchestration, treated by the parent as a tool. Use for a distinct domain, different governance, or reuse. Also used for Foundry agents, Fabric data agents, Microsoft 365 Agents SDK agents and A2A agents.

Rules from Microsoft's patterns guidance:

1. **Single response:** only one agent answers the user per turn, usually the parent. Sub-agents are researchers, not responders.
2. Tell each sub-agent it is a sub-agent and must not reply to the user. Repeat it in the delegated task: "Return your findings only. Don't reply to the user."
3. Use directive language (MUST, NEVER, ONLY).
4. One knowledge source per sub-agent; no overlap.
5. Distinct, accurate descriptions for routing.
6. Write the parent's pattern explicitly:
   ```
   When the user asks a question:
   1. Invoke both child agents to gather information.
   2. Wait for both to return their findings.
   3. Combine the findings into one answer.
   4. Give exactly one response to the user.
   ```
7. Don't assume a connected agent gets the conversation history; check the context setting and pass needed values as inputs.
8. A connected agent must not let the parent do something the parent isn't allowed to do. Treat the call like a powerful action.
9. Test with questions that match no sub-agent, and check the "nothing found" reply.
10. Use "ask" rather than "inform" when you expect the user to reply.

## Autonomous triggers

For agents started by an event (new email, new record, schedule):

- Send only the fields the agent needs in the trigger payload. Edit the payload in Power Automate.
- Give each trigger its own short instruction ("Triage the following supplier email").
- Check the trigger is genuine: sender allow-list, keyword, signed source.
- Limit what the trigger can lead to: "Only email the requester", "Only email after checking the policy document". Then enforce the same limits outside the model.

## Conversation design

- Three to five conversation starters that show the agent's real scope.
- A welcome message that says what the agent can and can't do in two lines.
- Confirm before any write action: summarise what will happen, ask yes or no.
- Cite sources for policy answers.
- Say clearly when nothing is found; never fill the gap.
- Offer a human route (mailbox, form, live agent) for anything it can't do.
