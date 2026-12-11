# What's changing, and how to design for it

Status as of 11 December 2026, from Microsoft's Ignite 2026 announcements (17–18 Nov), Microsoft Learn and Microsoft blogs. "Preview" features can change or disappear; never make one the only way a production agent does its core job. Use this file to add a short "Future-proofing" note to a Build Pack and to explain trade-offs to sponsors.

## 1. From topics to harnesses and skills

**What:** The Microsoft Copilot harness (GA, Nov 2026) replaces drawn conversation paths with instructions, skills, tools and workflows run by an agentic loop. Topics stay in the standard harness, which remains supported.

**Design for it:** Write procedures as self-contained, named steps with clear inputs and outputs, whichever harness you use. A well-written topic description and procedure ports to a skill with little rework. Keep Power Fx and Adaptive Card dependence to what is truly needed if a move is likely within a year.

## 2. Skills as the unit of reuse

**What:** Copilot Studio skills follow the open Agent Skills format (`SKILL.md`), the same format used by Claude Code and GitHub Copilot. Organisation-wide reuse of skills, tools and agents through Microsoft IQ is GA; central approval of plugins and skills in Agent 365 is GA; Browse skills and skill sharing in Copilot Studio are preview.

**Design for it:** Write company procedures (refund rules, triage playbooks, report formats) once as skills, with an owner and a version. Treat them like policy documents: reviewed, approved, retired.

## 3. Deterministic control around a reasoning core

**What:** Hooks (preview) run workflows at fixed points (start, before and after tool use, on errors). Workflows with agent nodes put judgement steps inside a fixed process, with human-in-the-loop gates.

**Design for it:** Put the reasoning where judgement is needed and keep the process skeleton deterministic. Enforce critical rules in the target system as well, since hooks fail open.

## 4. MCP everywhere, governed centrally

**What:** MCP servers are first-class tools in both harnesses (Streamable HTTP only). Agent 365 adds central MCP server registration and management (preview). Work IQ MCP write actions are blocked by default.

**Design for it:** Prefer an MCP server or a custom connector over raw HTTP. Register servers centrally, use OAuth with user identity, and review the tool list each server exposes.

## 5. Agents with their own identity, memory and triggers

**What:** Agent Accounts (public preview from December 2026, 100 credits per agent per month plus usage) give agents identity, memory and event triggers. Memory in Copilot harness agents is preview (memories deleted after 28 days of inactivity, per a July 2026 write-up). Event-driven "listen" triggers via Work IQ are preview.

**Design for it:** Decide now what an agent may remember and for how long, and tell users. Give autonomous agents the narrowest identity and permissions that work. Log every autonomous action.

## 6. Computer use for systems without APIs

**What:** Windows 365 for Agents as a computer-use tool: available in the standard harness; preview in the Copilot harness from December 2026; billed in credits, not covered by Microsoft 365 Copilot licences.

**Design for it:** Last resort. Ask whether an API, connector or export exists first. If computer use is needed, keep the task narrow and add a human check on outcomes.

## 7. Evaluation-driven building and model lifecycle

**What:** Built-in evaluation with graders including classification, capability use and content safety; runnable from APIs and pipelines. Copilot Agent Kit (preview) compares models before a migration. Model choice now includes reasoning models (and, per third-party reports, Claude models) in the Microsoft Copilot harness.

**Design for it:** Write the test set before building. Re-run it on every change, including model upgrades. Keep the set in source control with the agent.

## 8. Pro-code and local authoring

**What:** Copilot Studio CLI and MCP server (preview): build agents and workflows as local files and publish from the command line. Agents and workflows can be created from Copilot Cowork and Code (preview). Microsoft's experimental "Skills for Copilot Studio" plugin lets coding agents edit agent YAML.

**Design for it:** Even low-code teams benefit from treating agent definitions as source: export, diff, review behaviour changes (instructions, tools, permissions, test cases), not just syntax.

## 9. Usage-based billing and cost governance

**What:** The Microsoft Copilot and Customer Conversation harnesses bill per use from the first build action. Admins can allocate credits per environment and cap each agent monthly. Agent 365 cost management is preview; central cost policies across admin centres were announced.

**Design for it:** Every pack includes a credit estimate and the limits to set before building. Pilot to measure real use before wide release.

## 10. Governance moving to a shared control plane

**What:** Agent 365 (announced generally available on Microsoft's Security blog, 1 May 2026) is the inventory and control plane for agents across Microsoft and other platforms. Work IQ per-agent policies with human approval are preview: IT sets a ceiling, makers propose narrower policies, admins approve.

**Design for it:** Name two owners per agent, register it, and document what data and actions it may use. Agents without owners are now flagged.

## What not to over-invest in

- Classic trigger-phrase tuning for new agents: generative orchestration routes on descriptions.
- Huge instruction blocks: move situational content to skills or topics.
- Building one agent per small task: Microsoft's own guidance is to start with one agent and split only for clear reasons.
