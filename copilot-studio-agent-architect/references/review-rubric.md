# Review rubric

Use this to audit an existing Copilot Studio agent. Work from whatever the user can give: pasted instructions, a list of tools and topics with descriptions, knowledge source list, settings screenshots, a YAML export (VS Code extension or CLI), or a transcript of bad answers.

If you can't see something, score it "not seen" and list it in "what I need to see". Don't guess.

If the user doesn't say which harness the agent is on, infer it from what they pasted (topics and Adaptive Cards mean standard; skills and hooks mean Microsoft Copilot), say what you assumed, and carry on.

Load the reference file behind each area as you score it: `writing-for-the-orchestrator.md` (areas 2 to 4, 8), `tools-knowledge-and-integration.md` (5, 6), `security-and-governance.md` and `patterns.md` (6, 7, 10), `evaluation.md` (9), `cost-model.md` (if cost is in question).

## Score each area 0 to 3

0 = missing or harmful, 1 = weak, 2 = sound, 3 = strong.

- **Not seen:** leave the area out of the total and report the score as "x out of y scored". Never score something you couldn't see as 0 or 3.
- **Not applicable** (for example multi-agent on a single agent): score 3 only if the design is right to leave it out; otherwise score the gap.

| # | Area | Look for |
|---|---|---|
| 1 | Fit and harness | Is this the right product and harness for the job? Any blocker for its harness (Adaptive Cards on the Microsoft Copilot harness, a simple FAQ on an expensive runtime)? |
| 2 | Instructions | Present; Constraints / Response format / Guidance order; short; scope and out-of-scope rule; tools referenced by exact name; no tool lists; no system-behaviour asks (fallback, cards, multilingual) |
| 3 | Names and descriptions | Every tool, topic, skill, agent and knowledge source has a specific name and a description that says when to use it and, where needed, when not to; no two overlap |
| 4 | Inputs and outputs | Inputs typed, sourced and marked required; agent doesn't ask for what it already has; outputs used; failure behaviour defined |
| 5 | Knowledge | Right sources, no duplicates or stale versions, under limits (7 MB rule for SharePoint knowledge files; 512 MB for uploaded files), descriptions present, owners and refresh, languages configured in settings if users are multilingual |
| 6 | Actions and gates | Every write, send, payment or delete has confirmation and an enforced gate outside the model; recipients fixed or allow-listed |
| 7 | Security | Authentication on; user credentials by default; no hard-coded secrets; sharing scoped; MCP and HTTP tools governed; top-ten risk list checked |
| 8 | Multi-agent | Only split where justified; single-response rule; sub-agents told not to reply; distinct descriptions; context passed explicitly |
| 9 | Evaluation | A test set exists, includes out-of-scope, nothing-found and adversarial cases, and is re-run after changes |
| 10 | Operations | Solution-based ALM, three environments, owners, monitoring, credit limits, review rhythm |

Total out of 30 (or out of what you could score). Under half: rebuild the weak areas before more users get it. Half to 80%: fix the top findings. Over 80%: tune.

**Severity override.** Mark a finding **critical** if it can expose data to the wrong people, lets the agent move money, change shared records or send outside the company without an enforced gate, or puts secrets in instructions, topics or skills. A critical finding comes first in the report with "contain now" steps (for example: unshare, switch the connection to user credentials, turn the action off), whatever the total score. A high score never outranks a critical finding.

## Common findings and their fixes

| Finding | Fix |
|---|---|
| Instructions repeat every tool's purpose | Delete the list; move the content into each tool's description |
| "Be helpful and friendly" with no scope | Add the Constraints block with an out-of-scope reply |
| Tool named "Flow 1" or "Get data" | Rename to verb + object + system; rewrite description with when/when not |
| Two tools that do nearly the same thing | Merge or add "don't use for ..." to each |
| Agent asks users for their email or employee ID | Get it from the user profile, a Start hook or a lookup tool |
| Answers from an old policy version | Remove old files; one current document per topic; add owner and review date |
| "Never send external emails" only in instructions | Enforce in the flow (fixed recipients or domain check) and in data policy |
| Maker credentials on a write action | Switch to user credentials, or move the action into an approved workflow |
| Generic answers to everything | Check grounding settings, source descriptions and whether the file is over the size limit |
| Child agents both answering the user | Add the single-response pattern to the parent and "don't reply to the user" to each child |
| No test set | Write 20 cases from `evaluation.md` before changing anything, to get a baseline |

## Output template

```markdown
# Review: [agent name]

Reviewed [date] from [what the user gave]. Harness: [stated / assumed, and why].

**Verdict:** [one line, for example "Not safe to widen; fix the two critical findings this week."]

## Contain now
[Only if there is a critical finding. Numbered steps someone can do today.]

## Score
| # | Area | Score | One-line reason |
[...]
Total: [x] out of [y scored]. [Not seen: list.]

## Findings
### 1. [Title] (critical / high / medium / low; effort: minutes / hours / days)
- What's wrong:
- Why it matters:
- Fix: [finished text to paste, or the exact setting to change and where]

## What I need to see
[Things you couldn't check, and why each matters.]

## Tests that prove the fixes
[Five CSV rows tied to the findings.]

## Baseline test set
[If the agent has no test set: 20 rows following evaluation.md, as a separate CSV, with the method map.]
```
