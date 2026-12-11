# [Agent name]: Copilot Studio Build Pack

Prepared [date]. Product facts checked against Microsoft documentation as of [date]; see section 12 for anything to confirm in your tenant.

## 0. One-page summary

- **Goal:** As a [user], I need to [job] so that [outcome].
- **Who uses it:** [users, channel, monthly volume]
- **Recommendation:** [Copilot Studio agent / Agent Builder / workflow only / not ready], on the [Standard / Microsoft Copilot / Customer Conversation] harness.
- **It will:** [3 to 5 bullets]
- **It won't:** [2 to 4 bullets, including what stays with people]
- **Success after three months:** [measure]
- **Monthly cost:** about [low–high] Copilot Credits ([money] at [price per credit]). [What licences cover.]
- **Top risks:** [three, one line each, with the control]
- **Decisions needed:** [numbered, with owner]

## 1. Fit check

[Verdict in one sentence, with the reason. What else was considered and why not.]

## 2. Harness choice

- **Choice:** [harness]
- **Because:** [two strongest reasons]
- **Would change if:** [condition]
- **Preview features relied on:** [none / list, with fallback]

## 3. Process map

| # | Step | Type (Rule / Judgement / Human gate) | System or data | Built as |
|---|---|---|---|---|

## 4. Architecture

[One agent or several, and why. Component list.]

Patterns used (from patterns.md): [...]

Integrations:

| System | Route (connector, custom connector, gateway, MCP) | Owner | Limits and error handling | Test instance? |
|---|---|---|---|---|

## 5. Build content

### 5.1 Agent name and description

### 5.2 Instructions (paste-ready)

```
# Constraints

# Response format

# Guidance
```

### 5.3 Tools, topics, workflows and connected agents

For each:

```
Name:
Description:
Inputs:
Outputs:
On failure:
Credentials: user / maker / service identity (reason)
Called from: agent-level tool / topic / workflow (and how any requester input is bound)
Enforced in: [where any rule this tool must obey is enforced outside the model, or "none needed"]
Pattern: [from patterns.md, if any]
```

For task agents that return structured results: the output schema (JSON) and where it is validated.

### 5.4 Skills (Microsoft Copilot or Customer Conversation harness)

[Each as a complete SKILL.md in a fenced block.]

### 5.5 Hooks (if used)

| Event | Workflow does | Returns | Also enforced in |
|---|---|---|---|

### 5.6 Welcome message and conversation starters

[Chat agents only. For task agents: "None: no chat users" and why.]

## 6. Knowledge plan

| Source | Type | Owner | Refresh | Who can see it | Used for | Prep needed |
|---|---|---|---|---|---|---|

[Limits check.]

## 7. Security and governance

- Authentication:
- Credentials per connection:
- Data policy (connectors to allow):
- Zone and environments:
- Sharing:
- Human gates and where each is enforced:
- Autonomous trigger checks (if any):
- Personal data (fields shown, transcript access and retention, logs, sign-off):
- Licences and admin approvals needed (maker access, Power Automate premium, Teams app approval, connector or MCP approval):

| Top-10 risk | Status |
|---|---|

## 8. Cost estimate

| Event | Credits each | Count / month | Covered by M365 Copilot | Charged credits |
|---|---|---|---|---|

| Scenario | Monthly credits | Money (price per credit stated) |
|---|---|---|
| Low | | |
| Expected | | |
| High | | |

One-off build and test credits: [...]. Covered by Microsoft 365 Copilot: [yes/no/part]. Stand-in rates used: [list, or "none"].
Assumptions: [...]. Ways to cut cost: [two]. Credit limits and alerts to set: [...].

## 9. Evaluation

Identity the evaluation runs as: [...]

Test fixtures:

| Fixture | Setup |
|---|---|

Method map:

| Rows | Grading set (CSV) | Methods | Pass rule |
|---|---|---|---|

Go-live bar: [...]

Manual checks: [tool failure, hook failure, approval and reject paths, channels, languages]

```csv
Question,Expected response
```

## 10. Build steps

1.

## 11. Go-live and operations

- Environments and solution:
- Environment variables and connection references:
- Success measure after three months:
- Set up again in production:
- Pilot:
- Monitoring and review:
- Owners:
- Rollback:
- Future-proofing (from whats-changing.md):

## 12. Assumptions and open questions

**Assumptions**

**Confirm in your tenant**

**Questions (most important first, three at most)**
