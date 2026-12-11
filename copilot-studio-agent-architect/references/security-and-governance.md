# Security, governance, ALM and go-live

Sources: Microsoft Security blog "Copilot Studio agent security: top 10 risks" (12 Feb 2026), Learn guidance on autonomous agents (Nov 2026), zoned governance (2026), ALM (25 Nov 2026), Copilot Studio CAT posts on hooks and harness cost governance. See `sources.md`.

## Principle

Instructions shape behaviour. They don't enforce anything. Every rule whose breach would cost money, leak data or break trust needs a control outside the model: a data policy, a workflow approval, a check in the system being called, an authentication setting or a credit limit. The pack must say where each one lives.

## Top ten agent risks (Microsoft, Feb 2026)

Check the design against each. Write "applies / doesn't apply / mitigated by ...".

| # | Risk | Design response |
|---|---|---|
| 1 | Shared with the whole organisation or broad groups | Share with named security groups. Use Managed Environment sharing limits. |
| 2 | No authentication | Require authentication unless the agent only shows public content. Enforce through data policy. |
| 3 | HTTP request actions to arbitrary, non-HTTPS or odd-port endpoints | Use governed connectors or custom connectors. Block raw HTTP in data policy where possible. |
| 4 | Email sent to AI-chosen recipients or outside the company | Fix recipients in the flow or allow-list domains; human approval for external email; connector action control. |
| 5 | Dormant agents, connections and actions | Review inventory; remove unused tools; set an owner and review date. |
| 6 | Author (maker) authentication, including MCP tools with maker credentials | Default to user credentials. Written reason for each exception. |
| 7 | Hard-coded credentials in topics or actions | Environment variables of type secret backed by Azure Key Vault. |
| 8 | MCP tools added without oversight | MCP through data and connector policies, managed environments only, regular review of exposed tools. |
| 9 | Generative orchestration with no instructions | Always write instructions with scope and limits. |
| 10 | Orphaned agents whose owner has left | Two named owners; reassign or retire. |

Also check:

- **Prompt injection through content.** Anything the agent reads (email, documents, web pages, tool results) can carry instructions. Agents that read external content and can also send, write or delete are the riskiest combination. Limit what such an agent can do, fix recipients, and require approval for outbound actions.
- **Connected agents** must not let a parent do what it isn't allowed to do.
- **Data residency and labels:** sensitivity-labelled content behaves differently across source types.

## Personal data

Agents that show HR, payroll, customer or health data need five checks, written into the pack:

1. **Fields returned:** the minimum the job needs. Hours rather than pay, a status rather than the whole record. Fewer fields means less to leak and less in transcripts.
2. **Transcripts:** conversation transcripts are stored in Dataverse and can hold whatever the agent said. Decide who can read them (by default, people with access to the transcript table in the environment) and how long they're kept. Set both in the environment and the agent's settings, and check the current options in your tenant.
3. **Logs:** identifiers, times and counts only. No returned values.
4. **Retention:** align transcript and log retention with the company's records policy for that data type.
5. **Sign-off:** the data protection or privacy lead approves the field list and retention before the pilot.

## Governance zones

Microsoft's zoned model:

| Zone | Who builds | Typical tools | Controls |
|---|---|---|---|
| 1 Citizen | Anyone, for themselves or their team | Agent Builder, SharePoint agents; developer environments | Private agents, read-only, Microsoft 365 and Power Platform connectors only, runs as the user, sharing off |
| 2 Partnered | IT-approved makers building for other teams | Copilot Studio | Zone-specific connector policies, approved data sources, IT review before publishing, ALM pipelines |
| 3 Professional | Pro developers and IT, mission-critical | Copilot Studio, Microsoft Foundry | Strictest policies, Microsoft Purview, formal ALM, SLAs |

Place the agent in a zone and state what that implies for environment, connectors and approval to publish.

Data policy settings that matter for agents: unauthenticated use, individual channels, knowledge source types, individual connectors (and their actions), publishing generative AI agents, public web search, generative AI in regions without local model capacity. At agent level: generative orchestration, generative answers, authentication mode, web channel security.

Agent 365 is Microsoft's control plane for agents across platforms: inventory, central approval of plugins and skills (GA Nov 2026), MCP server management (preview), cost management (preview). Full management needs an Agent 365 or E7 licence; basic usage data is available without one.

## Autonomous agents

- Event-driven, not always running.
- Check triggers are genuine (sender allow-list, keyword, signed source). Authentication on the agent.
- Least privilege: read-only if the job is reading.
- Hard limits in code or platform controls, not instructions.
- Human approval for high-stakes actions.
- Log every trigger, decision and action. Feed into security monitoring with alerts for unusual access.
- Sandbox first, then staged rollout. Widen autonomy only as reliability is proven.

## Hooks are not a security boundary

In the Microsoft Copilot harness, hooks run at fixed points and can deny a tool call. They fail open: an error or timeout lets the call proceed. Use them as a first layer and enforce the same rule in the target system.

## Cost governance (Microsoft Copilot harness)

Credits are consumed from the first build action. Before makers start:

1. Allocate credits per environment; keep maker environments small and separate from funded production.
2. Set monthly credit limits per agent with alert thresholds. Agent limits don't cap the environment total, so watch both.
3. Route alerts to a named person who contacts owners.
4. Restrict who can draw on tenant-wide capacity.
5. Check new environments regularly; they can appear with tenant-pool draw switched on.

## ALM and go-live

### Environments

- At least three: development and test as Sandbox type, production as Production type. Restrict each with an Entra security group. Managed Environments on test and production.
- Changes only flow one way. Promote the same tested managed solution; don't rebuild between test and production.
- Keep knowledge source settings the same in every stage.

### Solutions

- Build inside a custom solution set as the preferred solution, with your own publisher and prefix.
- Export as managed for test and production.
- Use **Add required objects** before export. Import custom connectors before the connection references and the agent.
- Avoid periods in topic names (they block export).

### Moves with the solution / set up again in each environment

| Moves | Set up again |
|---|---|
| Agent and its components | Application Insights settings |
| Environment variable definitions | Manual authentication settings |
| Connection reference definitions | Direct Line and web channel security |
| | Channels, including Teams and Microsoft 365 Copilot |
| | Sharing with users and makers |
| | The connections behind each connection reference |

### Deployment options

Pipelines in Power Platform (low setup, approvals), GitHub Actions for Power Platform, Azure DevOps build tools, or the Copilot Studio CLI and MCP server (preview, for teams authoring agents as local files). Source control: Dataverse Git integration at solution level, or the VS Code extension and CLI at agent-definition level.

### Go-live checklist

- [ ] Evaluation set passes the agreed bar in test, run by a user with production-like permissions.
- [ ] Out-of-scope, nothing-found and adversarial cases behave as designed.
- [ ] Every human gate is enforced outside the model and tested.
- [ ] Authentication, sharing and channel settings configured in production.
- [ ] Data policy allows exactly the connectors needed.
- [ ] Credit allocation and per-agent limits set; alert owner named.
- [ ] Knowledge owners named, review dates set, content retirement process agreed.
- [ ] Two named agent owners and a monthly review in the calendar.
- [ ] Pilot group of 10 to 50 real users for two to four weeks before wide release.
- [ ] Monitoring: analytics, transcript access and retention set (see Personal data), Application Insights if used, feedback route for users.
- [ ] Rollback plan: how to unpublish or revert to the previous solution version.
- [ ] Support route: where users go when the agent can't help.

### After launch

Review monthly: top unanswered questions, failed tool calls, thumbs-down feedback, credit use against estimate, and new Microsoft features that change the design. Add every real failure to the evaluation set before fixing it, so it stays fixed.
