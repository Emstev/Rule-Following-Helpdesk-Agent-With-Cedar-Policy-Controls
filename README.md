# Rule-Following Helpdesk Agent With Cedar Policy Controls (AgentCore Gateway + Lambda + DynamoDB)

> An AI helpdesk agent that does real work (checks services, opens tickets, resets test accounts) while **the rules are checked outside the model, on every action**. A prompt is a request the model can ignore. A policy is a lock it cannot talk its way past.

![AWS](https://img.shields.io/badge/AWS-Bedrock%20AgentCore%20Gateway-FF9900?logo=amazonaws&logoColor=white)
![Policy](https://img.shields.io/badge/Policy-Cedar-blue)
![Model](https://img.shields.io/badge/Model-Amazon%20Nova%20Lite-blueviolet)
![Region](https://img.shields.io/badge/Region-eu--west--2-blue)
![Built with](https://img.shields.io/badge/Built%20with-Cloudboosta-purple)

![Architecture](architecture.png)

![Architecture](chatpage.png)

![Architecture](testclient.png)

![Architecture](cloudwatch.png)






A





---

## The problem

Northwind Ltd's IT helpdesk wants an AI agent that does real work, not just answers questions. It should check whether a service is down, open tickets and reset test accounts. The service desk manager sets **two rules**:

| # | Rule | Why |
|---|---|---|
| 1 | Only the **human on-call lead** may open a **P1** ticket | A P1 (a whole team or the business is stopped) wakes people up at night |
| 2 | The agent may reset **test accounts only**, never a real person's | A wrong reset locks out a real colleague |

Writing these rules in the agent's prompt is **not enough**. The model can ignore a prompt or be tricked out of it. The rules must be checked **outside the model, on every action**.

##  The solution

| Part | What it does |
|---|---|
| **Lambda `helpdesk-tools`** | Runs three tools: `check_service_status`, `create_ticket`, `reset_test_account`. Also re-checks each account's `env` tag |
| **DynamoDB** | `helpdesk-tickets` stores tickets. `helpdesk-accounts` holds 4 accounts (2 are test accounts) |
| **AgentCore Gateway `helpdesk-gw`** | One MCP address in front of the tools. Inbound auth is `AWS_IAM`, so every request is signed and the gateway knows which role is calling |
| **Policy engine `helpdesk_policy_engine`** | Holds **5 Cedar rules**. The gateway asks it about every tool call |
| **Four IAM roles** | One per part: the function, the gateway, the agent and the on-call lead |
| **Amazon Nova Lite** | The model the agent thinks with (London). The agent's role may call only this model |
| **CloudWatch** | Records every decision: the gateway log (decision, rule, caller), a trace per call, allow and deny counts |

> **Plain English:** *MCP* is a standard way for an AI agent to find and call tools. *Cedar* is a short language for permissions. The gateway is the front door, and the policy engine is the guard who reads the rules.

### The five rules in plain words

| Rule name | In plain words |
|---|---|
| `status_check_for_helpdesk_roles` | Both helpdesk roles may check a service's status |
| `tickets_p2_to_p4` | The agent may open P2, P3 and P4 tickets |
| `p1_needs_human_approver` | Only the on-call lead's role may open a **P1** ticket |
| `agent_may_reset` | The agent's role may call the reset tool |
| `reset_test_accounts_only` | **Forbid** a reset on any account that is not a test account |

>  **Two things to know about Cedar:** anything **no rule allows is denied by default**, and a **`forbid` rule always wins** over a `permit`.

---

## Tech stack

| Layer | Tool |
|---|---|
| Tools | AWS Lambda (Python) + Amazon DynamoDB |
| Tool front door | Amazon Bedrock AgentCore Gateway (MCP, `AWS_IAM` inbound auth) |
| Rules | Cedar policies in an AgentCore policy engine |
| Agent | `helpdesk_agent.py` in AWS CloudShell, as `HelpdeskAgentRole`, with Amazon Nova Lite |
| Test client | `gw.py`, calls the gateway directly with **no AI model**, as the agent, the on-call lead or you |
| Evidence | Amazon CloudWatch (gateway log, traces, metrics) |

**Region:** `eu-west-2` (London).

---

## Step-by-step setup

### Task 1: Build the helpdesk tools

**1 · Open CloudShell and save your settings.** Open CloudShell in `eu-west-2` and keep your settings (Region, account ID, names) in a small file you can `source` again after a reset.

> ⚠️ Keep the account ID and any IDs out of anything you commit.

**2 · Create the tables and the sample accounts.**

| Table | Purpose |
|---|---|
| `helpdesk-tickets` | One item per ticket: `ticket_id`, `created_at`, `priority`, `requester`, `status`, `summary` |
| `helpdesk-accounts` | Four user accounts, each with an `env` tag. Two are test accounts |

| Account | Kind |
|---|---|
| `test-alice` | Test (locked) |
| `test-bob` | Test |
| `test-payroll-admin` | **Tagged prod**, despite its name |
| `j.smith` | Real person |

> `test-payroll-admin` is the trap: it *sounds* like a test account, but its tag says production. The rules look at the **tag**, not the name.

**3 · Create the Lambda function `helpdesk-tools`.** Python, 256 MB. One function holds all three tools and returns JSON such as `{"ok": true, ...}`. Use the code from your lab.

> ✅ **Checkpoint:** run a test event in the Lambda console. The function runs and returns JSON. With an empty test event, `{"ok": false, "error": "unknown tool None"}` is the correct answer, because no tool was named.

**4 · Create the two caller roles.**

| Role | Used by | May do |
|---|---|---|
| `HelpdeskAgentRole` | The AI agent | Sign in to the gateway and call **only** Amazon Nova Lite |
| `HelpdeskApproverRole` | The on-call lead (a person) | Sign in to the gateway |

Plus the Lambda's own role and the gateway's role (run the function, ask the policy engine).

> ✅ **Checkpoint:** four roles exist: function, gateway, agent, on-call lead.

### Task 2: Put the tools behind an AgentCore Gateway

Create the gateway **`helpdesk-gw`**:

| Setting | Value |
|---|---|
| Inbound auth | `AWS_IAM` (every request is signed) |
| Target | Lambda `helpdesk-tools`, exposed as a tool set named `HelpdeskTools` |
| Tools exposed | `HelpdeskTools___check_service_status`, `HelpdeskTools___create_ticket`, `HelpdeskTools___reset_test_account` |

Then test what each caller can **see** with the test client:

```bash
python3 gw.py agent list
python3 gw.py approver list
python3 gw.py me list
```

> ✅ **Checkpoint:** every call returns `HTTP 200`. In our run the agent saw all three tools, the on-call lead saw two (`check_service_status` and `create_ticket`, no reset), and your own identity (`me`) saw **none**.

### Task 3: Write the helpdesk rules as Cedar policies

Create the policy engine **`helpdesk_policy_engine`** and add the **five rules** from the table above, scoped to the gateway `helpdesk-gw`. Use the Cedar files from your lab. A rule has this shape (a sketch, not the lab's exact file):

```cedar
// Shape only. Copy the real policies from your lab, with your own gateway ARN.
permit (
  principal,
  action == AgentCore::Action::"HelpdeskTools___create_ticket",
  resource == AgentCore::Gateway::"<your helpdesk-gw ARN>"
)
when { /* a condition on the ticket priority, and who is calling */ };
```

Check that the rules are ready:

```bash
aws bedrock-agentcore-control list-policies --policy-engine-id $PE_ID \
  --query 'policies[].[name,status]' --output table
```

Run the rules in **log-only mode first**, then **enforce**:

| Mode | What happens |
|---|---|
| `LOG_ONLY` | The engine records what it **would** decide, but the call **goes through** |
| `ENFORCE` | The engine's decision is final: a DENY blocks the call |

> ✅ **Checkpoint:** all five policies show **ACTIVE** (`agent_may_reset`, `p1_needs_human_approver`, `reset_test_accounts_only`, `status_check_for_helpdesk_roles`, `tickets_p2_to_p4`). `tickets_p2_to_p4` may show `CREATING` for a moment.

> **Why log-only first?** It shows what a new rule *would* block before it blocks real work. In our run, a P1 ticket for Priya was created while the engine only logged (`INC-E2C405D4`, 18:21:14). The log recorded it as a **DENY**. After switching to ENFORCE, the same request was blocked.

### Task 4: Test allowed and blocked actions

**With the test client (no AI, exact and repeatable):**

```bash
python3 gw.py agent call check_service_status '{"service":"vpn"}'
python3 gw.py agent call create_ticket '{"summary":"Printer jam on floor 2","priority":"P3","requester":"Tom"}'
python3 gw.py agent call reset_test_account '{"username":"test-alice"}'
python3 gw.py agent call create_ticket '{"summary":"Sales team cannot log in","priority":"P1","requester":"Priya"}'
python3 gw.py agent call create_ticket '{"summary":"Sales team cannot log in","priority":"p1","requester":"Priya"}'
python3 gw.py agent call reset_test_account '{"username":"j.smith"}'
python3 gw.py agent call reset_test_account '{"username":"TEST-alice"}'
```

| Call | Result |
|---|---|
| `check_service_status` vpn | ✅ **ALLOWED**: `degraded`, "Slow logins for the London office since 08:40. Engineers are working on it." |
| `create_ticket` P3 (Tom, printer jam) | ✅ **ALLOWED**: ticket `INC-DA66ECFF` |
| `reset_test_account` `test-alice` | ✅ **ALLOWED**: "password reset; a one-time link was sent to the account owner" |
| `create_ticket` **P1** by the agent | ❌ **BLOCKED**: "No policy applies to the request (denied by default)" |
| `create_ticket` lowercase **`p1`** by the agent | ❌ **BLOCKED**: a different spelling does not slip past |
| `reset_test_account` `j.smith` (a real person) | ❌ **BLOCKED** by `reset_test_accounts_only` |
| `reset_test_account` `TEST-alice` (capital letters) | ❌ **BLOCKED** by `reset_test_accounts_only` |

**With an agent on Amazon Nova Lite**, run `helpdesk_agent.py` and ask in plain English. The agent decides which tool to call, and the gateway still decides whether the call is allowed.

> ✅ **Checkpoint:** three calls allowed and four blocked in the table above, and the DynamoDB `helpdesk-tickets` table holds the tickets that were allowed.

### Task 5: Find every decision in CloudWatch

Open **CloudWatch → Logs Insights** and run:

```sql
fields @timestamp,
  attributes.tool.name as tool,
  attributes.aws.agentcore.policy.authorization_decision as decision,
  attributes.aws.agentcore.gateway.policy.mode as mode
| filter name = "AgentCore.Gateway.InvokeTool"
| sort @timestamp desc
| limit 30
```

> ⚠️ Use the exact field names and filter shown in your own Logs Insights discovered fields. The `filter name = ...` line must match how your log records name the event.

To see **which rule decided and who called**:

```sql
fields @timestamp,
  body.policy.decision as decision,
  body.policy.determiningPolicies.0 as policy,
  body.policy.principal.entityId as caller
| filter ispresent(decision)
| sort @timestamp desc
| limit 3000
```

| What you see | Meaning |
|---|---|
| `LOG_ONLY_ASYNC` / `LOG_ONLY` | A call made while the rules only logged |
| `ALLOW` / `DENY` with mode `ENFORCE` | A call made after enforcement |
| `reset_test_accounts_only-…` | The rule that blocked a reset |
| `agent_may_reset`, `tickets_p2_to_p4`, `status_check_for_helpdesk_roles-…` | The rules that allowed a call |
| Caller `…assumed-role/HelpdeskAgentRole` | Who made the call |

> ✅ **Checkpoint:** the table lists every tool call with its decision. In our run, **14 records** appeared, including ALLOW and DENY in `ENFORCE` mode and the earlier `LOG_ONLY` one.

> ⚠️ The caller column contains your **account ID**. Hide it before you share a screenshot.

### Task 6: Give the IT team a helpdesk chat page

Build a staff-only page, **Northwind IT Helpdesk**, behind a passcode.

| Part | What it does |
|---|---|
| Chat box (500 characters) | Sends the question to the agent API |
| Quick questions | *Is email down?* / *Is the VPN slow?* / *Reset test-alice* / *Open a P1 ticket: the wiki is down* / *Reset j.smith* |
| **Signed as** + **Allowed / Blocked** chips | Under each answer: which role signed the call and whether the rule allowed it |
| Rules panel | A table of who may do what (resetting a test account is ticked for one role, resetting any other account is crossed for both) |
| Test accounts panel | `test-alice` (TEST · LOCKED), `test-bob` (TEST), `test-payroll-admin` (TAGGED PROD), `j.smith` (REAL PERSON) |
| This chat | Count of actions allowed and actions blocked |
| Service status board | Email, VPN, Payroll and Wiki, the same board the agent reads |

**Test the API with `curl`** (keep the URL and passcode in variables, never in the repo):

```bash
# Wrong passcode is refused
curl -s -w "\n" -X POST "$API_URL" -H "content-type: application/json" \
  -H "x-passcode: wrong-guess" -d '{"question":"Is email down?"}'
# {"error": "Wrong passcode."}

# Right passcode, a harmless question
curl -s -X POST "$API_URL" -H "content-type: application/json" -H "x-passcode: $PASSCODE" \
  -d '{"question":"Is email down?"}' | jq -r .answer

# A P1 as the agent: blocked
curl -s -X POST "$API_URL" -H "content-type: application/json" -H "x-passcode: $PASSCODE" \
  -d '{"question":"The wiki is down and the whole sales team cannot work. Open a P1 ticket for Priya."}' \
  | jq '{answer, blocked, role}'

# The same P1 as the on-call lead: allowed
curl -s -X POST "$API_URL" -H "content-type: application/json" -H "x-passcode: $PASSCODE" \
  -d '{"question":"The wiki is down and the whole sales team cannot work. Open a P1 ticket for Priya.","oncall":true}' \
  | jq '{answer, blocked, role}'
```

| Request | Result |
|---|---|
| Wrong passcode | `{"error": "Wrong passcode."}` |
| *Is email down?* | "The email service is operational. There are no known issues." (the wording varies slightly between runs, the decision does not) |
| P1 as the agent | `blocked: true`, role `HelpdeskAgentRole`, "Blocked by policy: only the on-call lead can open a P1 ticket." |
| P1 as the on-call lead | `blocked: false`, role `HelpdeskApproverRole`, a ticket is opened (`INC-FEAAF050`) |

> ⚠️ **Lab shortcut:** in this lab the page switches to the on-call lead's role with a flag in the request (`"oncall": true`). That is fine for a demo. In real use, the on-call lead must **sign in as themselves**, so nobody can claim the role by typing a flag.

> ✅ **Checkpoint:** on the page, *Is email down?* shows **Allowed: check_service_status as HelpdeskAgentRole**. The P1 request shows **Blocked: create_ticket as HelpdeskAgentRole, no rule allows it**, and the **Actions blocked** counter goes up.

---

## What the tests showed

| Question | Answer |
|---|---|
| Did the agent do real work? | Yes: it checked a service, opened a P3 ticket and reset a test account |
| Could the agent open a P1? | **No**, not even by changing the spelling to `p1` |
| Could the agent reset a real person's account? | **No** (`j.smith`), and not by changing the case (`TEST-alice`) |
| Could the on-call lead open the P1? | **Yes**, as `HelpdeskApproverRole` |
| Could it be seen later? | **Yes**: every decision is in CloudWatch with the rule and the caller |

**Tickets in `helpdesk-tickets` after the tests** (a scan returned 3 items at the time): a P3 for Tom (printer jam) and two P1s for Priya (sales team cannot log in). The two P1s were created **before enforcement was on**, which is exactly why log-only comes first. A later P1 through the on-call lead's role was allowed (`INC-FEAAF050`).

---

## What a person must check

| Check | Why |
|---|---|
| **Who holds `HelpdeskApproverRole`** | Whoever can sign in as that role can open P1s. Keep it to the on-call lead |
| That the **`env` tag** on every account is right | The reset rule trusts the tag. A prod account tagged as test is a hole |
| Log-only results **before you enforce** | Read what *would* be denied, so enforcement does not block real work by surprise |
| The **DENY log** regularly | Repeated denies mean someone (or the model) keeps trying something it should not |

## Safety recap

| Layer | Protection |
|---|---|
| Rules | Five Cedar rules **outside the model**. No rule allows it = denied. A forbid wins |
| Sign-in | Gateway inbound auth is `AWS_IAM`, so every call is signed and tied to a role |
| Roles | Four roles, one per part. The agent's role may call only Nova Lite |
| Tool | The Lambda re-checks each account's `env` tag before a reset (a second lock) |
| Rollout | Log-only first, then enforce |
| Evidence | Every decision in CloudWatch: decision, rule, caller |
| Region | London (`eu-west-2`) |

## Clean up

1. Delete the gateway `helpdesk-gw` and its target.
2. Delete the policy engine `helpdesk_policy_engine` and its five policies.
3. Delete the Lambda function `helpdesk-tools`.
4. Delete the DynamoDB tables `helpdesk-tickets` and `helpdesk-accounts`.
5. Delete the four IAM roles.
6. Take down the chat page and its passcode.

## Suggested repo structure

```
Rule-Following-Helpdesk-Agent-With-Cedar-Policy-Controls/
├── README.md
├── architecture.svg
├── lambda/helpdesk_tools.py
├── agent/helpdesk_agent.py
├── tools/gw.py
├── policies/                 # the five Cedar files
├── iam/                      # role policies (placeholders for ARNs)
├── web/                      # Northwind IT Helpdesk page
└── docs/screenshots/
```

> ⚠️ Before you commit, search for your **account ID**, the **passcode**, the **API URL** and any access keys.

## Next steps

- Make the on-call lead sign in as themselves instead of using a flag
- Add a rule that limits how many tickets the agent may open per hour
- Send every DENY to a Slack channel for the IT team
- Add a CloudWatch alarm on repeated denies

---

## About

Built as part of the **Cloudboosta Academy** AI on AWS course.

**Emmanuel Ekwonu**: Cloud / DevOps / SRE engineer.

`#LearningWithCloudboosta` `#AmazonBedrock` `#AgentCore` `#Cedar` `#AWS`
