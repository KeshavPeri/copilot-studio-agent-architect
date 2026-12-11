# Tools, knowledge and integration

Figures checked on Microsoft Learn between 4 and 11 December 2026 and mostly apply to the standard harness. They change often; see `sources.md` and check before quoting.

## Choosing how to connect to a system

| Need | Use | Notes |
|---|---|---|
| A Microsoft or SaaS system with a Power Platform connector | Connector tool | Fastest. Governed by data policies. Check the action you need exists. |
| A fixed multi-step process (get data, branch, update, notify) | Agent flow (standard) or workflow (Microsoft Copilot harness) | Deterministic, auditable, can include approvals. Agent flows triggered by the agent while a Microsoft 365 Copilot user chats are covered by that licence; autonomous runs are charged. |
| A system inside the company network (on-premises API or database) | Custom connector or flow through the **on-premises data gateway**, or through an API gateway the company already runs | Microsoft's cloud can't reach a private network on its own. Record the gateway owner, the gateway cluster for failover, the firewall route and who approves it. Treat it as a build dependency with its own lead time. Check gateway support for the connector type in your tenant. |
| A system with an MCP server | MCP tool | Streamable HTTP transport only; SSE support ended August 2025. Auth: none, API key (header or query), OAuth 2.0 (dynamic discovery, dynamic, or manual). Access runs through connectors, so data policies apply. Review every tool the server exposes and who controls changes to it. |
| A REST API with no connector | Custom connector (OpenAPI) or HTTP request | Prefer a custom connector: it can be governed and reused. Raw HTTP requests to arbitrary endpoints are one of Microsoft's top ten agent risks. |
| A specialist agent elsewhere (Foundry, Fabric data agent, Agents SDK, A2A) | Connected agent | See multi-agent rules in `writing-for-the-orchestrator.md`. |
| A legacy app with no API | Computer use (Windows 365 for Agents) | Available in the standard harness; preview in the Microsoft Copilot harness from December 2026. Slow, costly, fragile; use only when nothing else works. Not covered by Microsoft 365 Copilot licences. |
| Classification, extraction, summarising with a fixed prompt | Prompt tool (standard) or skill / instructions (Microsoft Copilot harness) | |
| Document processing at volume | Content processing tools | Billed per page. |

For every integration, record: authentication (user or maker credentials), API limits and expected volume, error handling, and who owns the system.

### User versus maker credentials

- **User credentials:** the action runs as the person chatting. They only see and change what they are allowed to. Default choice.
- **Maker credentials:** every user acts with the maker's access. This is privilege escalation by design. Use only for read-only lookups of non-sensitive shared data, with a written reason. Microsoft lists published agents using author authentication, and MCP tools using maker credentials, among its top ten risks.

### Workflows (Microsoft Copilot harness and standalone)

Workflows give a process its structure: defined steps, branching, hand-offs and an audit trail. They work in both directions: a workflow can call an agent through an agent node for judgement steps, and an agent can call a workflow as a tool. An agent node can be set to contact a named person if it needs clarification. Microsoft has guidance on choosing deterministic versus AI steps, inline versus referenced agents, human-in-the-loop gates, and workflow credit planning (November 2026).

Release status: Microsoft's blog of 10 April 2026 says agent nodes in workflows are "available now in all regions" but doesn't say generally available. Some workflow features used with the Microsoft Copilot harness were described as preview in mid-2026. Check the status of each workflow feature you rely on in your tenant, and record any preview one in the pack's risks.

Licensing: agent flows and workflows built in Copilot Studio are billed in Copilot Credits. A Power Automate cloud flow that the agent or a workflow calls follows Power Automate licensing, so premium connectors in it (for example SQL Server or Finance and Operations) need a Power Automate premium licence for its owner. Check in your tenant before you promise a cost.

Use a workflow, not instructions, for: approvals, anything with money, compliance steps, anything that must be audited.

### MCP in the Microsoft Copilot harness

The main MCP page on Learn describes the standard harness. The Microsoft Copilot harness has its own page for adding an MCP server (under the harness's documentation, preview as of Dec 2026). Read that one when building on the new harness. For servers that expose many tools, follow "Trimming a first-party or vendor MCP server" in `patterns.md`.

### Hooks (Microsoft Copilot harness, preview)

Hooks run a workflow at a fixed point, whether the model chooses to or not.

| Event | Inputs | Can |
|---|---|---|
| Start | session metadata | add context (user's country, role, language) |
| User prompt submitted | prompt | replace the prompt (for example redact an ID number) |
| Pre tool use | tool name, parameters | allow, deny with a reason, or change parameters |
| Post tool use | tool name, parameters, result | replace the result before the model sees it |
| After tool failure | tool name, parameters, error | add guidance such as a retry rule |
| Error | error, context, recoverable | retry, skip or abort |

Hooks can be scoped to specific tools or all tools (including built-in ones like web search and bash).

**Hooks fail open.** If the workflow errors, times out or returns something unreadable, the agent carries on as if the hook wasn't there. So a hook is a good first check but never the only one. The system the tool calls must enforce the same rule. Redaction in a hook doesn't remove data the platform already received or stored. Test the failure path of every hook.

## Knowledge

### Source types

| Source | Auth | Notes |
|---|---|---|
| Public website | none | Up to 25 sites with generative orchestration. |
| Uploaded documents (stored in Dataverse) | none | Everyone who can use the agent sees answers from them. Syncs every 4 to 6 hours. No sensitivity label support. |
| SharePoint | user's Entra ID | Up to 25 URLs with generative orchestration. Queried live; relies on SharePoint search indexing, so new files can lag. Supports sensitivity labels. Users need at least Read on the site. |
| Dataverse | user's Entra ID | Up to 2 sources per agent, 15 tables each. |
| Enterprise data through Copilot connectors (Microsoft Search) | user's Entra ID | For systems such as ServiceNow or Confluence indexed into Microsoft Search. |
| Azure AI Search, Bing Custom Search, custom data | varies | Standard harness. Custom data and Bing Custom Search can't be agent-level sources with generative orchestration; put them in a generative answers node. Azure AI Search isn't supported in the Microsoft Copilot harness. |

More than 25 sources: the orchestrator filters sources by their descriptions before searching. Write a description for every source.

### Limits worth checking early (standard harness, Oct 2026)

- 500 knowledge sources per agent; file upload up to 512 MB; 500 uploaded files.
- SharePoint files used as knowledge for generative answers: **up to 7 MB**. With a Microsoft 365 Copilot licence in the same tenant and tenant graph grounding with semantic search turned on, up to 200 MB. Check the quotas page for whose licence counts; the wording has changed before. This catches many projects late. Split large documents.
- Don't mix these up: the 512 MB figure is for files **uploaded** to the agent, the 7 MB figure is for **SharePoint** files used as knowledge, and neither applies to a file a tool or workflow reads directly.
- SharePoint knowledge file types: DOC/DOCX, PPT/PPTX, PDF.
- OneDrive or uploaded SharePoint folders: 1,000 files, 50 folders, 10 levels per source.
- SharePoint lists: 15 lists, 120,000 rows total; queries return the first 2,048 rows.
- Images are read only inside PDFs.
- Files labelled Confidential or Highly Confidential, or password protected, may give no answers.

### Preparing content

Most bad answers come from bad documents. Before connecting a source:

1. Remove old versions and duplicates. Two versions of a policy means the agent may quote the wrong one.
2. Put one topic per document where you can, with clear headings and the effective date near the top.
3. Convert scanned PDFs to text. Turn key tables into text or a list.
4. Split very large documents, and any SharePoint knowledge file over 7 MB unless the 200 MB condition above is met.
5. Name files the way users ask ("Travel expense policy 2026", not "POL-FIN-017-v3-final").
6. Name an owner and a review date for each source. Add a step to the go-live plan for retiring content.
7. Check permissions: with user-authenticated sources, people only get answers from what they can open.

### Official sources

Mark the authoritative sources as official in the knowledge settings where available, so they are preferred over general content.

## Authentication

| Mode | Standard | Microsoft Copilot | Use when |
|---|---|---|---|
| No authentication | yes | yes | Public website content only. Never with actions or internal data. Microsoft lists unauthenticated agents in its top ten risks. |
| Authenticate with Microsoft (Entra ID) | yes | yes | Internal agents in Teams and Microsoft 365. Default. |
| Manual (custom OAuth provider) | yes | no | External identity providers, customer portals. |

Agent evaluation runs as the signed-in maker and supports only no authentication and Microsoft authentication.

Where users can be multilingual: set the agent's primary and secondary languages in the agent's settings (standard harness). Test each language with its own rows. Check what the Microsoft Copilot harness supports in your tenant.

Making the agent available in Teams for many users usually needs a Teams admin to approve the app in the Teams admin center. Put that step and its owner in the go-live plan.

## Channels

Standard: Teams and Microsoft 365 Copilot, websites, SharePoint, WhatsApp, Dynamics 365 Contact Center, mobile and custom apps through Direct Line. Microsoft Copilot harness: Teams/Microsoft 365 and website only. Check what each channel renders (Markdown, Adaptive Cards, images) before designing answers. Live-agent hand-off has two patterns: bot-as-an-agent and bot-in-the-loop.

## Throughput (standard harness)

Quotas apply per Dataverse environment. Generative AI messages: 50 to 100 per minute depending on capacity packs, 100 per minute for pay-as-you-go and Microsoft 365 Copilot users, 10 per minute in trial and developer environments. Each model response has a five-minute timeout. For a launch to a large population, run a representative pilot and plan for these limits before asking Microsoft for more.
