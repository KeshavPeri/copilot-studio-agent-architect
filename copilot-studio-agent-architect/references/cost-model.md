# Cost model

Copilot Studio usage is measured in **Copilot Credits**. Checked on Microsoft Learn and microsoft.com on 11 December 2026. Rates change; always say "as of Dec 2026" and check `sources.md`.

## Buying credits

- Capacity pack: **$200 per month for 25,000 credits** (about $0.008 per credit).
- Pay-as-you-go: billed monthly through an Azure subscription. Microsoft's pricing page points to Azure for the per-credit rate; check it before quoting money.
- Copilot Credit Pre-purchase Plan (P3): pay up front, up to 20% saving.
- Microsoft 365 Copilot ($30 per user per month) includes building internal agents on the standard harness, and covers standard-harness usage by licensed users (see below).

When converting credits to money, state the price per credit you used.

## Standard harness rates (Learn, updated 24 Nov 2026)

| Event | Credits | Covered for a Microsoft 365 Copilot user? |
|---|---|---|
| Classic answer (scripted topic response) | 1 | Yes |
| Generative answer (grounded answer) | 2 | Yes (see note 2) |
| Agent action (tool call, topic chosen by orchestration, etc.) | 5 | Yes (not computer use) |
| Tenant graph grounding (per message) | 10 | Yes |
| Agent flow actions | 13 per 100 actions | Yes only when triggered by the agent while a licensed user chats; autonomous runs are charged |
| AI tools, basic model | 1 per 10 responses (or 0.1 per 1,000 tokens) | Yes |
| AI tools, standard model | 15 per 10 responses (or 1.5 per 1,000 tokens) | Yes |
| AI tools, premium / reasoning model | 10 per 1,000 tokens | Yes |
| Content processing | 8 per page | Yes |

Notes:

1. "Covered" applies only when the user holds a Microsoft 365 Copilot licence and the agent runs under that user's identity, within fair-use limits. It doesn't apply to the Microsoft Copilot harness, to customers, or to unlicensed staff.
2. Generative answers in agents built with Agent Builder in Microsoft 365 are free unless they use tenant graph grounding.
3. Reasoning models: feature rate plus 10 credits per 1,000 billed tokens (input, output including reasoning tokens, and cache writes; cache reads are free).
4. When an environment runs out of credits, new agent flow runs are blocked; the agent itself isn't.

## Microsoft Copilot harness

Usage-based. Credits cover model tokens, tools (knowledge, MCP and others) and the harness itself. Charges start with the first build action, including preview chats, evaluations and natural-language authoring. Microsoft doesn't publish a simple per-event table for it in the docs; use the **Copilot Studio agent-use estimator** (microsoft.github.io/copilot-studio-estimator) and the Copilot Credits licensing guide, then validate with a pilot and the agent's Monitor page. Microsoft reports the harness used 45% fewer input tokens than the standard harness in its own tests.

Agent Accounts (agents with their own identity, memory and triggers): 100 credits per agent per month plus usage, public preview from December 2026.

### How to estimate (Microsoft Copilot harness)

There is no published per-event table, so build the estimate from tokens and tool calls, label every rate you borrow as a stand-in, and replace the stand-ins with the estimator and pilot figures as soon as you have them.

1. **Tokens per run.** Add up what the agent reads and writes in one run: instructions and loaded skills (count a page of text as about 500 to 700 tokens), each document it reads (a dense contract or report page is about 500 to 800 tokens), each tool result, and its output. Multiply by about 1.5 to 3 for the agent's own reasoning turns, which re-read context.
2. **Stand-in token rate.** Use the standard harness's AI tools rates as stand-ins: about 1.5 credits per 1,000 tokens for a standard model, 10 per 1,000 for a reasoning model. Write "stand-in rate" next to each.
3. **Tool calls.** Count each tool, MCP and knowledge call. Use 5 credits each as a stand-in (the standard harness agent action rate).
4. **Workflow actions** around the agent: 13 credits per 100 actions (published rate for agent flows; check it applies to the workflows you use).
5. **Per run × runs per month**, then low, expected and high cases (short versus long documents, retries).
6. **Add the build cost.** Preview chats, natural-language authoring and every evaluation run are charged. Cost one evaluation run as rows × credits per run, and plan for 8 to 10 runs before go-live.
7. **Add 25% margin**, then convert to money with a stated price per credit.

Microsoft 365 Copilot licences cover none of the Microsoft Copilot harness's usage.

### Pay-as-you-go price

Microsoft's Copilot Studio pricing page sends you to Azure pricing for the pay-as-you-go rate. Historically it was $0.01 per credit. If you can't confirm the current figure, write "assumed $0.01, confirm in Azure pricing".

## How to estimate (standard harness)

1. Define one typical conversation or run for each main scenario. Count the billable events in it: generative answers, agent actions (each tool call or topic chosen by orchestration), tenant graph grounding, flow actions, AI tool calls.
2. Multiply by credits per event. When orchestration picks a topic that then calls an agent flow, count the topic as one agent action (5) plus the flow's actions; this is the safer reading until your Monitor page shows otherwise.
3. Multiply by monthly volume. Split volume between users covered by Microsoft 365 Copilot and everyone else, by expected use, not headcount, if you know who uses it most (for example, licensed managers may chat more). Use headcount share only when you have nothing better, and say so.
   - Only count usage as covered when the agent runs as that user.
   - **Service or maker-credential tools called while a licensed user chats:** Microsoft's rate table covers agent flows triggered while a licensed user chats, but whether a tool running under a service identity counts as "running as the user" isn't spelled out. Show the expected case as **charged**, give the covered figure beside it, and confirm on the agent's Monitor page during the pilot.
   - A fixed message node (for example the topic's reply after a flow) counts as a classic answer (1 credit); a generative answers node counts 2.
4. Add autonomous runs and flow actions separately; they are charged even for licensed users.
5. Take off covered usage first, then add a margin of 25% for retries, clarifying turns and testing to what is left.
6. Give a range (low, expected, high) rather than one number.
7. If they will buy capacity packs, round the expected total up to whole packs of 25,000 and say how much headroom that leaves.

Example layout:

| Event per conversation | Credits | Count | Subtotal |
|---|---|---|---|
| Generative answer | 2 | 2 | 4 |
| Agent action (ticket status lookup) | 5 | 1 | 5 |
| **Per conversation** | | | **9** |
| × 3,000 conversations, 40% by unlicensed users | | 1,200 | 10,800 |
| + 25% margin | | | 13,500 credits ≈ $108 at $0.008; buys as 1 capacity pack of 25,000 |

## Design choices that cut cost

- Answer stable FAQs with a scripted topic (1 credit) rather than a generative answer (2).
- Avoid tenant graph grounding (10 per message) unless answer quality needs it.
- Use one well-described tool instead of several overlapping ones; each extra call is 5 credits.
- Don't use a reasoning model for simple lookups.
- Batch autonomous work (one run per hour, not per record) where timing allows.
- Don't put a simple job on the Microsoft Copilot harness.
- Set per-agent monthly limits and alerts before the first build (Microsoft Copilot harness).
