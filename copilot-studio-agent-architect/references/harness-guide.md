# Harness guide

Checked against Microsoft Learn on 11 December 2026. See `sources.md` for links.

## Is it an agent?

Answer these in order. Stop at the first "yes".

| Question | If yes |
|---|---|
| Is the knowledge missing, wrong, or owned by nobody? | **Not ready.** Fix the content and ownership first. An agent grounded on bad documents gives confident wrong answers. |
| Is every step a fixed rule, with no reading, judging or conversation? | **Workflow or Power Automate flow, no agent.** Cheaper and more predictable. |
| Is it a personal or small-team helper that only answers from SharePoint and connector content, with no actions? | **Agent Builder in Microsoft 365 Copilot.** Copy it to Copilot Studio later if it needs actions. Agent Builder can't call external services, can't be used in Teams group or 1:1 chats, and auto-sharing of SharePoint files works only with specific security groups. |
| Does it need actions in other systems, workflows, autonomous triggers, customers or external channels, approvals, or governed sharing across departments? | **Copilot Studio agent.** Go on to choose a harness. |
| Is it mission-critical, pro-code, needs custom models or tight SLAs? | **Copilot Studio with pro-code parts, or Microsoft Foundry.** Copilot Studio can connect to Foundry agents. Say this is beyond a low-code build. |

## The three harnesses

A harness is the runtime between the model and the agent's configuration. You pick it when you create the agent. You can't move an agent from the Microsoft Copilot harness to the standard harness. Copilot Studio can create a Microsoft Copilot harness copy from a standard agent (preview), but that is a rebuild, not a conversion. Standard and Microsoft Copilot agents can't call each other (per a 1 Dec 2026 practitioner comparison; check before relying on it).

### Standard harness

For bounded, rule-based agents and structured conversations.

- Building blocks: instructions, topics (trigger, nodes, variables), tools (connectors, agent flows, prompts, HTTP, MCP), knowledge, child agents, connected agents, Power Fx, Adaptive Cards, system topics (fallback, on error, conversation start).
- Orchestration: generative orchestration (the model picks topics, tools, knowledge and agents from their descriptions) or classic orchestration (trigger phrases).
- Authentication: none, Microsoft Entra ID, or manual (custom OAuth).
- Channels: Teams and Microsoft 365 Copilot, websites, SharePoint, WhatsApp, Dynamics 365 Contact Center, and others.
- Billing: per-event Copilot Credits (see `cost-model.md`). Billing starts at publish. Usage by a user with a Microsoft 365 Copilot licence, with the agent running as that user, is included (fair-use limits apply). Autonomously triggered agent flows are always charged.
- Best for: help desks, FAQ and policy agents, intake and routing, form-like data collection, high-volume and fast replies, anything that needs Adaptive Cards or fixed paths.

### Microsoft Copilot harness

For long-running, multi-step work that must reason, handle exceptions, use several tools and produce files. Generally available since Ignite, 17 November 2026. Previously called the **GitHub Copilot harness**; the old name still shows in some URLs, blog posts and the admin centre's Harness column.

- Building blocks (Build tab): instructions, knowledge, tools (connectors, MCP, workflows), skills (`SKILL.md`), model choice (including reasoning models), connected agents (Copilot Studio, Foundry, A2A, Microsoft 365 Agents SDK), memory (preview), hooks (preview), triggers (preview).
- Built-in document skills for CSV, Word, HTML, Markdown, PDF, PowerPoint and Excel. Creates and edits Office and PDF files. A sandbox runs Python and bash.
- Tabs: Build, Preview, Evaluate, Monitor.
- Not supported: Adaptive Cards, prompt tools (use skills), Azure AI Search as knowledge (use Foundry IQ as a tool or an Azure AI Search connector action), custom entities, manual authentication (Entra ID and none only), channels other than Teams/Microsoft 365 and website, Dataverse for Teams environments. Computer use is planned (Windows 365 for Agents preview from December 2026).
- Billing: usage-based Copilot Credits for model tokens, tools and the harness itself, **from the first build action**, including preview chats and evaluations. No individual Copilot Studio user licence needed.
- Best for: account and meeting preparation, compliance checks, invoice-to-PO matching with exceptions, research and report writing, data clean-up on a schedule.

### Customer Conversation harness

For customer-facing voice and chat, contact-centre style. Generally available since 18 November 2026.

- A primary agent routes to specialist sub-agents and can escalate to a human.
- Supports generative skills (instruction-based) and topic skills (deterministic flows), memory, file uploads per conversation.
- Channels: demo site (testing only, don't share with customers), web chat, Teams Phone, Dynamics 365 Contact Center, Genesys, bring-your-own contact centre. Connecting a contact centre needs an Omnichannel admin.
- Optional voice biometrics needs Dynamics 365 apps.
- Billing: usage-based, scaled by conversation complexity and modality (digital, generative voice, premium voice).

## Choosing

Score the scenario against these and pick the harness with the most hits. Write the two strongest reasons.

| Signal | Points to |
|---|---|
| Fixed sequence of questions; forms; Adaptive Cards; approval cards in chat | Standard |
| Very high volume, fast short answers | Standard |
| Strict "answer only from my documents" rule | Standard (the Microsoft Copilot harness has no grounded-only switch) |
| Manual (custom) authentication, SharePoint or WhatsApp channel | Standard |
| Most users hold Microsoft 365 Copilot licences and the agent runs as them | Standard (cost covered) |
| Task takes many steps, several systems, and must adapt when a step fails | Microsoft Copilot |
| Reads or produces Word, Excel, PowerPoint or PDF files as part of the job | Microsoft Copilot |
| Needs a reasoning model or the newest agent features | Microsoft Copilot |
| Runs on a schedule or event and does real work without a person present | Either; Microsoft Copilot if the work involves judgement across sources |
| External customers by voice or chat, with hand-off to staff | Customer Conversation |

Mixed cases happen: a Microsoft Copilot harness agent does heavy back-office work on a schedule, and a standard harness agent answers people in Teams. The two can't call each other directly (as of Dec 2026), so hand work over through a workflow or a Dataverse table, and treat them as two agents with their own tests, costs and owners. See "Hand-off between harnesses" in `patterns.md`. If one harness can do the whole job, use one.

Over-provisioning warning, in Microsoft's words: "a more capable harness can overwork a simple problem, increasing Copilot Credit consumption and latency without improving the outcome."

Governance note: there is no tenant switch to turn the Microsoft Copilot harness off. Admins control it through who can build, which data and connectors are allowed, sharing, and credit limits per environment and per agent.

## Moving to the Microsoft Copilot harness

Move only for a clear gain in a real scenario: better task quality, long-running work, a specific model, or more efficient orchestration. A working standard agent does not need to move.

### Process

1. **Confirm the benefit** in one sentence. If you can't, stop and recommend staying.
2. **Check blockers:** Adaptive Cards (no replacement, the main blocker), system topics that intercept messages such as "On message received" (no replacement), a grounded-only requirement, heavy Power Fx, manual authentication, SharePoint/WhatsApp/Contact Center channels.
3. **Write evaluations first** from what the agent must achieve. Run them on the current agent to get a baseline.
4. **Inventory by purpose,** not by component.
5. **Rebuild:** instructions first, then skills, tools, workflows, memory or Dataverse, sandbox.
6. **Compare scenario by scenario** with the same evaluations. Done means the core journeys pass, not that every old part was copied.
7. **Plan cost and governance:** credits for build, test, evaluation and run; environment and agent credit limits; rollback or side-by-side plan.

### Mapping

| Standard | Microsoft Copilot harness |
|---|---|
| Topic that runs a procedure | Skill |
| Topic that performs one action or lookup | Tool |
| Topic that collects input, calls a service and formats output | Split: skill for the procedure, tool for the call |
| Agent flow | Workflow |
| Prompt tool (classification, summary, sentiment) | Instructions, or a skill; inline agent if it needs tools |
| Power Fx | Tool or skill helper code, sandbox code, or a workflow |
| Variables | Conversation history (short), memory (per user), Dataverse (durable), sandbox (derived) |
| System variables (user's department, role, channel) | A tool the agent calls first, or a "Start" hook that adds context |
| Topic triggers | Hooks |
| Knowledge | Reconnect; describe the grounding strategy in instructions |
| Fallback topic | Instructions, knowledge and evaluations |
| On Error topic | Instructions on how to handle specific errors; "After tool failure" and "Error" hooks |
| Code interpreter | Sandbox |
| Adaptive Cards | No replacement |
| Child agents | Re-design: skill, connected agent or workflow agent node |

Knowledge sources, Power Fx and child agents must be rebuilt by hand. The upgrade itself consumes credits.
