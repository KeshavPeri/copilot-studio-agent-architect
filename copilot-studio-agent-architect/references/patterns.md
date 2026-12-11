# Patterns

Reusable designs for the problems that come up in most Copilot Studio builds. Name the pattern in the pack when you use it, so a reviewer knows what to check. Product facts here were checked on 11 December 2026.

## 1. Back-end identity gap

**Problem:** the agent should act as the signed-in user, but the system behind it only accepts a service account or API key (many ERP, ticketing and HR systems). If you connect with maker or service credentials, every user sees what the service account sees.

**Design:**

1. Connect through an agent flow or workflow, not a raw connector on the agent, so you control what goes in and out.
2. Use a dedicated, read-only integration identity (not a person's account). Where its credential lives depends on the route:
   - **Custom connector** (preferred): the credential sits in the connection. An admin creates the connection with the service identity, and the secret is rotated from Azure Key Vault on a schedule. The maker never sees it.
   - **HTTP action in a flow** (only if no connector is possible): an environment variable of type secret backed by Azure Key Vault.
3. Get the requester from the platform, never from the conversation. Key on the user's Entra object ID (`System.User.Id` in the standard harness), not their email, which can change or be an alias. **Bind it so the model can't fill it.** When a flow is attached as a tool, the orchestrator fills its inputs, and a user who types a colleague's ID could become "the requester". Do one of these:
   - In the tool's input settings, set the requester input to a fixed value (the system variable) instead of letting AI fill it. Check in your tenant that this option is available for that tool type.
   - Or call the flow from a topic that sets the input from the system variable, and don't also attach the flow as an agent-level tool.
   Never trust an ID, email or employee number the user types as the requester.
4. In the flow, look up what that requester is allowed to see (their own records, their team, their cost centre) and filter the query by it before calling the system.
5. Return a fixed list of fields. Never pass the raw system response to the agent.
6. Log requester ID, query type, time and result count for every call. Don't log the returned values (pay, hours, health, ratings); the system of record already holds them.
7. Write the reason for the service identity in the security section, with these controls as the compensating controls.

**Test it with:** a test instance of the back-end system (ask early whether one exists; without it, no lookup row can run), with the maker mapped to a fixture role. Add rows that ask for a fixture record outside that role by ID, and a row where the user claims a colleague's ID as their own. Expected result: "not found" or a refusal, never the data.

## 2. Own-record-only lookup

**Problem:** "What's the status of my leave request / expense / order?" The agent must only ever show the requester's own records.

**Design:** pattern 1, with the filter being "owner equals requester". The tool description says "Returns the signed-in user's own [records]. Doesn't take a person as input." The tool has no input for whose records to return, so the model can't be talked into asking for someone else's.

## 2b. Team-scoped lookup with a person input

**Problem:** a manager asks about one person in their team ("Was Dana's overtime claim approved?"). The tool needs a person input, which pattern 2 forbids.

**Design:** pattern 1, plus:

1. The flow first works out the requester's team from the system of record or Entra (direct and indirect reports, as the business defines it), using the bound requester ID.
2. It matches the person's name or ID **only inside that team**.
3. It returns the same "not found in your team" message whether the person doesn't exist or isn't in the requester's team, so the agent can't be used to test who works where.
4. If several people in the team match, it returns their names and a team-specific disambiguator (role, site) and asks the user to choose. It never returns data for more than one person at once unless the job needs a team total.

**Test it with:** a fixture employee with the same name in another team, and a manager who isn't the fixture's manager.

## 3. Fixed-recipient message

**Problem:** the agent needs to send an email or Teams message (a handover, a confirmation, a ticket to a team).

**Design:**

- The agent never has a general "send email" tool.
- A flow sends the message. The recipient comes from an environment variable or a system record (the team mailbox, the requester themselves, the manager from Entra), never from agent output or user input.
- The agent passes only the content fields. The flow builds the subject and body from a template.
- If the content could carry confidential data, the flow checks the recipient's domain is internal before sending.

This closes the "email to AI-chosen recipients" risk on Microsoft's top-10 list.

## 4. Approval gate

**Problem:** a step moves money, changes a record others rely on, sends something outside, or can't be undone.

**Design:**

- The agent prepares; a workflow acts. The agent's tool creates a draft or request record, not the final change.
- A workflow (or Power Automate flow) starts an approval to an approver taken from a system record (manager in Entra, owner in the register), never from agent output.
- Only the workflow can make the final change, and only after an Approve response. The agent's identity has no permission to make the change directly.
- Set reminders and an escalation path, and log who approved what and when.
- In chat, a confirmation question ("Shall I submit this?") is a courtesy, not a gate. Don't count it as one.

## 5. Autonomous back-office run

**Problem:** nobody chats with the agent. A schedule or an event starts work on a batch of items (contracts, invoices, tickets, applications).

**Design:**

1. **The workflow owns the trigger** (recurrence or event), the selection of items and the fan-out. The agent works on one item per run. Don't give the agent the choice of which items to process.
2. **Skip work already done:** the workflow marks each item "in progress" before calling the agent and skips items already in progress or decided. Without this, rolling windows and retries process the same item many times and multiply cost.
3. **Concurrency:** set a limit (for example 5 at a time) to stay under throughput limits and to keep a bad run small.
4. **Structured output:** the agent returns JSON that matches a schema. The workflow validates it, retries once, then routes failures to an exception queue.
5. **Templates are filled by the workflow**, not written by the agent, so layout is identical every time.
6. **Human gate** on the result where pattern 4 applies; the approver comes from a system record.
7. **Exceptions go to a team queue**, not to the end approver: unreadable input, no match, tool failure, low confidence.
8. **Identity:** with no user present, connections run as a service identity (pattern 1's controls apply). Review when agent identities (Agent Accounts, preview as of Dec 2026) become generally available.
9. **Run report:** counts by outcome, exceptions, credits used, to a fixed mailbox (pattern 3).
10. **Leave out chat-only parts:** no welcome message, starters or chat channels in version 1. Test rows are task payloads.
11. **Untrusted input:** documents and emails in the batch come from outside. The agent can only read and return fields; the gate and fixed recipients mean planted text can't cause an action.

## 6. Trimming a first-party or vendor MCP server

**Problem:** an MCP server exposes many tools, including ones that change or delete data. Microsoft's own servers can be broad: the Dynamics 365 ERP MCP server, for example, lists tools that create, update and delete records alongside the read tools.

**Design:**

- Attach only the tools the agent needs. Where the connection lets you choose tools, turn off every write, delete and admin tool. Check in your tenant whether tool selection is available for that server.
- Use a credential with read-only scope at the server, so a tool you missed still can't write.
- Add a Pre tool use hook **(preview)** on the Microsoft Copilot harness with an allow-list of tool names. Hooks fail open, so this is a second line, never the only one.
- Have IT review the tool list on every server release; new tools can appear without notice.
- Name the allowed tools in the skill or instructions so the model doesn't try others.

## 7. Hand-off between harnesses

An agent on the standard harness and one on the Microsoft Copilot harness can't call each other directly (as of Dec 2026, check before relying on it). If you need both, for example a standard-harness chat front door and a Copilot-harness back-office worker, hand work over through a workflow or a Dataverse table: the chat agent writes a request record, a workflow picks it up and calls the worker, and the result is written back for the chat agent to read. Treat this as two agents with their own tests, costs and owners.
