# Deploying the Food Agent to AWS, from zero

This guide takes you from "no AWS account" to a running food agent on **Amazon Bedrock AgentCore Runtime**, with long-term memory, logs and traces, a budget alert, and a clean teardown at the end. Follow the steps in order. Each step ends with a check so you know it worked before moving on.

![Architecture of the food agent](docs/architecture.gif)

**What gets created in your AWS account**

| Resource | What it is for |
|---|---|
| AgentCore Runtime `foodagent_FoodAgent` | Runs `food_agent_runtime.py` as a serverless agent |
| AgentCore Memory `FoodMemory` | Stores conversations and extracts each user's food preferences |
| IAM execution role | Lets the runtime call Bedrock and the memory (created for you) |
| CloudFormation stack `AgentCore-foodagent` | Holds all of the above so one command can delete it |
| CDK bootstrap stack `CDKToolkit` | A small S3 bucket the CLI uses to upload your code (created once per account and region) |
| CloudWatch log group + traces | Logs and X-Ray style traces for every request |

**Tools used:** AWS CLI, Python 3.12 or 3.13, Node.js 20+, `uv`, and the **AgentCore CLI** (`@aws/agentcore`, version 1.7 when this guide was written).

> **Heads-up for anyone who used the old guide:** the Python "starter toolkit" (`pip install bedrock-agentcore-starter-toolkit`, `agentcore configure` / `agentcore launch`) is deprecated. This guide uses the new AgentCore CLI (`agentcore create` / `agentcore deploy`). The old default model, Claude 3.5 Haiku, is no longer offered on Bedrock, so the code now uses **Claude Haiku 5.5** (`us.anthropic.claude-haiku-5-5`).

> **Which computer?** Commands are written for macOS or Linux (bash/zsh). On Windows, install [WSL](https://learn.microsoft.com/windows/wsl/install) and run everything inside the Ubuntu terminal; JSON quoting in PowerShell is painful.

---

## Contents

- [Part A: AWS account](#part-a-aws-account)
  - [1. Create an AWS account](#1-create-an-aws-account)
  - [2. Protect the root user](#2-protect-the-root-user)
  - [3. Create a budget alert](#3-create-a-budget-alert)
  - [4. Create your everyday admin user](#4-create-your-everyday-admin-user)
- [Part B: Tools on your computer](#part-b-tools-on-your-computer)
  - [5. Install and sign in to the AWS CLI](#5-install-and-sign-in-to-the-aws-cli)
  - [6. Install Python, Node.js, uv and the AgentCore CLI](#6-install-python-nodejs-uv-and-the-agentcore-cli)
  - [7. Get the code](#7-get-the-code)
- [Part C: Turn on the Claude model in Bedrock](#part-c-turn-on-the-claude-model-in-bedrock)
  - [8. Check the model is available in your region](#8-check-the-model-is-available-in-your-region)
  - [9. Submit the one-time Anthropic form and test the model](#9-submit-the-one-time-anthropic-form-and-test-the-model)
- [Part D: Run the agent on your computer](#part-d-run-the-agent-on-your-computer)
  - [10. Python virtual environment and a first local run](#10-python-virtual-environment-and-a-first-local-run)
- [Part E: Deploy to AgentCore](#part-e-deploy-to-agentcore)
  - [11. Create the AgentCore project](#11-create-the-agentcore-project)
  - [12. Test the project locally with `agentcore dev`](#12-test-the-project-locally-with-agentcore-dev)
  - [13. Turn on tracing (once per account)](#13-turn-on-tracing-once-per-account)
  - [14. Deploy](#14-deploy)
  - [15. Invoke the deployed agent](#15-invoke-the-deployed-agent)
  - [16. Prove memory works across sessions](#16-prove-memory-works-across-sessions)
  - [17. Logs, traces and metrics](#17-logs-traces-and-metrics)
  - [18. Change the code or model and redeploy](#18-change-the-code-or-model-and-redeploy)
- [Part F: Costs, problems and cleanup](#part-f-costs-problems-and-cleanup)
  - [19. What costs money](#19-what-costs-money)
  - [20. Troubleshooting](#20-troubleshooting)
  - [21. Tear everything down](#21-tear-everything-down)

---

## Part A: AWS account

### 1. Create an AWS account

1. Go to <https://portal.aws.amazon.com/billing/signup> and follow the sign-up flow. You need an email address, a phone number and a credit or debit card.
2. When asked for a plan, choose the **Paid plan**. New accounts get USD 100 in credits (plus up to 100 more for completing activities) on either plan, and the credits still apply on the Paid plan. The Free plan only allows selected services and excludes some AWS Marketplace offers, and Claude models on Bedrock are billed through AWS Marketplace, so the Free plan may block this project. If you already picked the Free plan, you can switch later at **Billing → Free Tier → Upgrade plan**.
3. Choose **Basic support (free)**.

**Check:** you can sign in at <https://console.aws.amazon.com/> with your email and password. This login is the **root user**: it can do anything, including close the account, so you will stop using it after step 4.

### 2. Protect the root user

1. Sign in as root, click your account name (top right) → **Security credentials**.
2. Under **Multi-factor authentication (MFA)**, choose **Assign MFA device** and add an authenticator app (Google Authenticator, Authy, 1Password, ...) or a passkey.
3. Do **not** create access keys for the root user.

**Check:** sign out and back in; you are asked for the MFA code.

### 3. Create a budget alert

Do this before anything can cost money. A budget only sends emails; it does not stop spending, but it tells you early.

1. In the console search bar, open **Billing and Cost Management** → **Budgets** → **Create budget**.
2. Choose **Use a template** → **Monthly cost budget**.
3. Budget amount: for example `10` (USD). Email recipients: your email.
4. **Create budget**. AWS emails you at 85% and 100% of actual spend, and when the forecast goes over 100%.

Optional but useful: in **Billing → Billing preferences**, turn on **Receive Free Tier usage alerts** and **Receive CloudWatch billing alerts**.

**Check:** the budget shows in the Budgets list with status "OK".

> You can also create the budget from the CLI later (after step 5):
>
> ```bash
> ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
> aws budgets create-budget --account-id "$ACCOUNT_ID" \
>   --budget '{"BudgetName":"monthly-10-usd","BudgetLimit":{"Amount":"10","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST"}' \
>   --notifications-with-subscribers '[{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":80,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":"you@example.com"}]}]'
> ```

### 4. Create your everyday admin user

For a personal project, one IAM user with admin rights and MFA is the simplest safe setup.

1. Open **IAM** → **Users** → **Create user**.
2. User name: for example `admin-<yourname>`. Tick **Provide user access to the AWS Management Console**, choose **I want to create an IAM user**, set a password, and untick "must create a new password" if you like.
3. **Permissions options** → **Attach policies directly**. Tick:
   - `AdministratorAccess`
   - `SignInLocalDevelopmentAccess` (lets this user sign in to the AWS CLI with `aws login` in step 5)
4. **Create user**. Copy the **Console sign-in URL** shown at the end (it looks like `https://123456789012.signin.aws.amazon.com/console`).
5. Sign out of root, sign in with the new user via that URL, then go to **IAM → Users → your user → Security credentials → Assign MFA device** and add MFA for this user too.

**Check:** you are signed in as `admin-<yourname>` (top right shows `admin-<yourname> @ 1234-5678-9012`).

> **Prefer SSO?** IAM Identity Center is the AWS-recommended option for organisations with several people or accounts. It adds setup steps (enable Identity Center, create a user and a permission set, then `aws configure sso`). For one person and one account the IAM user above is fine. If you do use Identity Center, sign in with `aws sso login` instead of `aws login` in step 5.

---

## Part B: Tools on your computer

### 5. Install and sign in to the AWS CLI

1. Install AWS CLI **version 2.32 or newer** by following <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>.

   ```bash
   aws --version        # must print aws-cli/2.32.0 or higher
   ```

2. Sign in. This opens your browser; sign in as your `admin-<yourname>` user (not root). You get short-lived credentials that refresh automatically for up to 12 hours, so no access keys are stored on disk.

   ```bash
   aws login
   ```

   No browser on this machine (for example a remote server)? Use `aws login --remote` and open the link it prints on another device.

3. Set the default region. This guide uses **US East (N. Virginia), `us-east-1`**, which supports both AgentCore and the model.

   ```bash
   aws configure set region us-east-1
   export AWS_REGION=us-east-1
   ```

   Add `export AWS_REGION=us-east-1` to your `~/.bashrc` or `~/.zshrc` so new terminals have it too.

**Check:**

```bash
aws sts get-caller-identity
```

It prints your 12-digit `Account` and an `Arn` ending in `user/admin-<yourname>`. If you see `root`, run `aws login` again and sign in as the IAM user. When credentials expire (after about 12 hours), just run `aws login` again.

### 6. Install Python, Node.js, uv and the AgentCore CLI

| Tool | Version | Install | Check |
|---|---|---|---|
| Git | any | <https://git-scm.com/downloads> | `git --version` |
| Python | 3.12 or 3.13 | <https://www.python.org/downloads/> (macOS: `brew install python@3.13`) | `python3 --version` |
| Node.js | 20 or newer | <https://nodejs.org/> (LTS) | `node --version` |
| uv | latest | `curl -LsSf https://astral.sh/uv/install.sh \| sh` | `uv --version` |

> Use Python 3.13 or older for this project. Some of the agent's dependencies may not have builds for newer Python versions yet, and the project pins `<3.14`.

Now the AgentCore CLI (it is a Node.js tool):

```bash
npm install -g @aws/agentcore
agentcore --version          # 1.7.0 or newer
```

If you ever installed the old Python starter toolkit, remove it, because both use the `agentcore` command name:

```bash
pip uninstall -y bedrock-agentcore-starter-toolkit 2>/dev/null || true
```

Optional: the CLI sends anonymous usage data. To turn it off: `agentcore config telemetry.enabled false`.

Docker is **not** needed. The CLI packages the Python code as a zip and AgentCore runs it on its managed Python runtime.

**Check:** all five `--version` commands above print a version.

### 7. Get the code

```bash
git clone https://github.com/karthick-dkk/aws-ai-agent-deploy.git
cd aws-ai-agent-deploy
ls
# food_agent_runtime.py  food-agent.ipynb  pyproject.toml  requirements.txt  ...
```

What matters for deployment:

- `food_agent_runtime.py`: the agent. It reads three settings from environment variables:
  - `MODEL_ID` (default `us.anthropic.claude-haiku-5-5`)
  - the memory ID: `MEMORY_FOODMEMORY_ID` (set automatically by the AgentCore CLI in step 11), or `MEMORY_ID` if you set it yourself. Without a memory ID the agent still answers, just without memory.
  - `AWS_REGION` (set automatically by AgentCore)
- `pyproject.toml`: the dependency list the AgentCore CLI uses.
- `requirements.txt`: the same packages, for a plain `pip install`.

---

## Part C: Turn on the Claude model in Bedrock

Bedrock no longer has a "Model access" page where you switch models on. Most models are available straight away. Anthropic (Claude) models need one extra thing: a **one-time use-case form** per account.

### 8. Check the model is available in your region

The code calls Claude Haiku 5.5 through the **US cross-region inference profile** `us.anthropic.claude-haiku-5-5`. A profile lets Bedrock send each request to whichever US region (us-east-1, us-east-2, us-west-2) has capacity. Haiku 5.5 is only offered through profiles, not as a plain in-region model ID.

```bash
aws bedrock list-inference-profiles --region $AWS_REGION \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId,'haiku')].[inferenceProfileId,status]" \
  --output table
```

**Check:** the table contains `us.anthropic.claude-haiku-5-5` with status `ACTIVE`.

Also check that the model is not being retired:

```bash
aws bedrock get-foundation-model --model-identifier anthropic.claude-haiku-5-5 \
  --region $AWS_REGION --query 'modelDetails.modelLifecycle'
```

It should say `"status": "ACTIVE"`. If it says `LEGACY`, the model will be removed soon: pick a newer Claude model from `aws bedrock list-inference-profiles` and use its ID wherever this guide says `us.anthropic.claude-haiku-5-5` (see step 18 for changing it after deployment).

> **Using a region outside the US?** Use the profile for your geography instead, for example `eu.anthropic.claude-haiku-5-5` (Europe), `jp.` (Japan), `au.` (Australia) or `global.anthropic.claude-haiku-5-5` (any region worldwide). Make sure AgentCore is offered in that region: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html>.

### 9. Submit the one-time Anthropic form and test the model

1. In the console, open **Amazon Bedrock** (region **N. Virginia** in the top right).
2. Go to **Model catalog**, search for **Claude Haiku 5.5**, and open it.
3. Choose **Open in playground** (or **Chat/Text playground** and select the model). The first time, Bedrock asks you to fill in the **Anthropic use case details** form. Describe the project honestly (for example "Personal learning project: a food recommendation chatbot") and submit. Approval is usually immediate.
4. Send "hello" in the playground to confirm it answers.

Now test the same model from the CLI:

```bash
aws bedrock-runtime converse \
  --model-id us.anthropic.claude-haiku-5-5 \
  --messages '[{"role":"user","content":[{"text":"Say hello in five words."}]}]' \
  --inference-config '{"maxTokens":300}' \
  --region $AWS_REGION \
  --query 'output.message.content[?text].text' --output text
```

**Check:** a short greeting is printed. If you get `AccessDeniedException`, wait a few minutes after submitting the form and try again; see [Troubleshooting](#20-troubleshooting) for other causes.

---

## Part D: Run the agent on your computer

### 10. Python virtual environment and a first local run

This runs the agent as a plain Python program, without memory, to prove the code, your credentials and the model all work together.

```bash
cd aws-ai-agent-deploy
python3 -m venv .venv
source .venv/bin/activate             # Windows WSL: same command
pip install --upgrade pip
pip install -r requirements.txt

python food_agent_runtime.py
```

You should see `Starting Food Agent on Bedrock AgentCore Runtime`. The server listens on port 8080. Leave it running.

In a **second terminal**:

```bash
curl -s localhost:8080/ping
# {"status":"Healthy",...}

curl -s -X POST http://localhost:8080/invocations \
  -H 'Content-Type: application/json' \
  -H 'X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: local-session-00000000000000000000000001' \
  -d '{"prompt":"Suggest a quick vegetarian dinner","actor_id":"food-lover-001"}'
```

**Check:** you get a dinner suggestion back (it may take 5 to 20 seconds because the agent searches the web first). The server terminal logs `No memory ID set - running WITHOUT memory`; that is expected for now. Stop the server with `Ctrl+C` and leave the virtual environment with `deactivate`.

The request format is the one the deployed agent uses too:

```json
{ "prompt": "your message", "actor_id": "a stable ID for this user" }
```

`actor_id` decides whose memories are loaded and saved. Keep it the same for the same person. If you leave it out it defaults to `default_user`.

---

## Part E: Deploy to AgentCore

### 11. Create the AgentCore project

The AgentCore CLI keeps everything it deploys in a small project folder. Create it inside the repo:

```bash
cd aws-ai-agent-deploy
agentcore create --name foodagent --skip-git
cd foodagent
```

Add the runtime (your agent) and pass the model ID as an environment variable:

```bash
agentcore add runtime --name FoodAgent --language python \
  --environment-variables '{"MODEL_ID":"us.anthropic.claude-haiku-5-5"}'
```

Add the memory. The strategy below matches what the code reads: a `USER_PREFERENCE` strategy whose records go to `user/{actorId}/food_preferences`. Events are kept 7 days.

```bash
agentcore add memory --name FoodMemory --event-expiry-duration 7 \
  --strategies '[{"type":"USER_PREFERENCE","name":"FoodPreferences","description":"Food preferences, dietary restrictions, favourite dishes","namespaceTemplates":["user/{actorId}/food_preferences"]}]'
```

> Don't change the namespace in one place without the other: `food_agent_runtime.py` reads from `user/<actor_id>/food_preferences`. The CLI also uses this namespace to scope the runtime's IAM permissions.

Copy the agent code into the folder the CLI created. The CLI expects the entrypoint to be called `main.py`:

```bash
cp ../food_agent_runtime.py app/FoodAgent/main.py
cp ../pyproject.toml app/FoodAgent/pyproject.toml
```

Your project now looks like this:

```
foodagent/
├── agentcore/
│   ├── agentcore.json      # what to deploy: runtime FoodAgent + memory FoodMemory
│   └── cdk/                # infrastructure code the CLI generates (don't edit)
└── app/FoodAgent/
    ├── main.py             # copy of food_agent_runtime.py
    └── pyproject.toml      # dependencies
```

When you deploy, the CLI sets `MEMORY_FOODMEMORY_ID` on the runtime and gives the runtime's IAM role exactly the permissions it needs: Bedrock model calls, this memory, and CloudWatch logs. You don't write any IAM policy yourself.

**Check:**

```bash
agentcore build
```

It ends with `built project 'foodagent'` and prints `runtimeVersion PYTHON_3_14 -> PYTHON_3_13`. That line is fine: the CLI picked Python 3.13 because `pyproject.toml` asks for `<3.14`.

### 12. Test the project locally with `agentcore dev`

`agentcore dev` runs the same code the way AgentCore will, on your machine, and reloads it when you save a file.

```bash
agentcore dev
```

Wait for `Agent 'FoodAgent' is running on port 8080.` The first run takes a minute while `uv` installs dependencies into `app/FoodAgent/.venv`.

In a **second terminal** (inside `foodagent/`):

```bash
agentcore invoke --runtime FoodAgent --local \
  --payload '{"prompt":"I love spicy food. Suggest a snack.","actor_id":"food-lover-001"}'
```

**Check:** the answer is printed, followed by a status line such as `status=200 ...`. The dev server logs `No memory ID set - running WITHOUT memory`: memory doesn't exist yet, it is created by the deploy. Stop the dev server with `Ctrl+C`.

> Want memory in local runs too? After step 14, put `MEMORY_ID=<your memory id>` in `foodagent/agentcore/.env.local`. `agentcore dev` loads that file, and it is git-ignored.

### 13. Turn on tracing (once per account)

AgentCore sends traces (the step-by-step timeline of each request: model calls, tool calls, memory calls) to CloudWatch through X-Ray. You need to switch on **CloudWatch Transaction Search** once per account and region:

1. Open **CloudWatch** → **Application Signals (APM)** → **Transaction search**.
2. Choose **Enable Transaction Search**, tick **ingest spans as structured logs**, and **Save**.

Or with the CLI:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws logs put-resource-policy --policy-name TransactionSearchXRayAccess --policy-document "{
  \"Version\": \"2012-10-17\",
  \"Statement\": [{
    \"Sid\": \"TransactionSearchXRayAccess\",
    \"Effect\": \"Allow\",
    \"Principal\": {\"Service\": \"xray.amazonaws.com\"},
    \"Action\": \"logs:PutLogEvents\",
    \"Resource\": [
      \"arn:aws:logs:$AWS_REGION:$ACCOUNT_ID:log-group:aws/spans:*\",
      \"arn:aws:logs:$AWS_REGION:$ACCOUNT_ID:log-group:/aws/application-signals/data:*\"
    ],
    \"Condition\": {
      \"ArnLike\": {\"aws:SourceArn\": \"arn:aws:xray:$AWS_REGION:$ACCOUNT_ID:*\"},
      \"StringEquals\": {\"aws:SourceAccount\": \"$ACCOUNT_ID\"}
    }
  }]
}"
aws xray update-trace-segment-destination --destination CloudWatchLogs
```

**Check:** `aws xray get-trace-segment-destination` shows `"Destination": "CloudWatchLogs"` (status may say `PENDING` for a few minutes, then `ACTIVE`).

The agent is already instrumented: the CLI starts it with `opentelemetry-instrument`, using the `aws-opentelemetry-distro` package listed in `pyproject.toml`.

### 14. Deploy

```bash
agentcore deploy
```

What happens:

1. The first time only, the CLI "bootstraps" the account and region for CDK (creates the `CDKToolkit` stack with an S3 bucket for uploads).
2. It packages `app/FoodAgent` with its dependencies (built for the ARM64 Linux that AgentCore uses) and uploads the zip.
3. It creates or updates the `AgentCore-foodagent` CloudFormation stack: the memory, the IAM role and the runtime.

The first deploy takes roughly 5 to 10 minutes, mostly waiting for the memory to become active.

**Check:**

```bash
agentcore status
```

It lists the runtime `FoodAgent` and the memory `FoodMemory` as deployed, with their IDs and ARNs. Note the **memory ID** (looks like `foodagent_FoodMemory-AbCdEf1234`) for step 16. You can also see everything in the console: **CloudFormation → Stacks → AgentCore-foodagent**, and **Amazon Bedrock AgentCore → Runtime** / **Memory**.

### 15. Invoke the deployed agent

```bash
agentcore invoke --runtime FoodAgent \
  --payload '{"prompt":"Hi! I love spicy South Indian food and I am allergic to peanuts.","actor_id":"food-lover-001"}'
```

**Check:** you get a friendly answer that mentions spicy South Indian dishes. The first call after a deploy can take 10 to 30 seconds (cold start).

Notes:

- Without `--session-id`, the CLI starts a new session each time. To continue the same conversation, pass the same session ID on each call. Session IDs must be at least 33 characters; a UUID works:

  ```bash
  SESSION=$(python3 -c "import uuid; print(uuid.uuid4())")
  agentcore invoke --runtime FoodAgent --session-id "$SESSION" \
    --payload '{"prompt":"Give me a dinner idea","actor_id":"food-lover-001"}'
  ```

- `--user-id` on `agentcore invoke` is a different thing (an HTTP header). This agent reads the user from `actor_id` in the payload.
- Calling from your own Python code instead of the CLI: use boto3's `bedrock-agentcore` client, `invoke_agent_runtime(agentRuntimeArn=..., runtimeSessionId=..., payload=json.dumps({...}))`. The runtime ARN is in `agentcore status`. The caller needs the `bedrock-agentcore:InvokeAgentRuntime` permission.

### 16. Prove memory works across sessions

The agent saves every turn as a memory **event** (short-term memory). In the background, the `USER_PREFERENCE` strategy reads those events and writes long-term **records** like "allergic to peanuts". That extraction usually takes 30 to 60 seconds.

1. Teach it something (if you didn't already in step 15):

   ```bash
   agentcore invoke --runtime FoodAgent \
     --payload '{"prompt":"Remember: I am vegetarian, I love spicy food, and I am allergic to peanuts.","actor_id":"food-lover-001"}'
   ```

2. Wait about a minute, then look at the stored records (replace the ID with yours from `agentcore status`):

   ```bash
   MEMORY_ID=foodagent_FoodMemory-AbCdEf1234
   agentcore memory record list --id "$MEMORY_ID" --namespace user/food-lover-001/food_preferences
   ```

   You should see records about being vegetarian, liking spicy food and the peanut allergy.

3. Ask in a **brand-new session** (a new session ID means no chat history is carried over):

   ```bash
   agentcore invoke --runtime FoodAgent \
     --session-id "$(python3 -c 'import uuid; print(uuid.uuid4())')" \
     --payload '{"prompt":"What should I eat tonight?","actor_id":"food-lover-001"}'
   ```

   **Check:** the answer is vegetarian, spicy, and avoids peanuts, even though you didn't repeat any of that.

4. Ask the same question as a different user:

   ```bash
   agentcore invoke --runtime FoodAgent \
     --payload '{"prompt":"What should I eat tonight?","actor_id":"someone-else-002"}'
   ```

   **Check:** a generic answer. Each `actor_id` has its own memories.

### 17. Logs, traces and metrics

**Logs from the terminal**

```bash
agentcore logs runtime --name FoodAgent --since 30m          # search the last 30 minutes
agentcore logs runtime --name FoodAgent --tail               # follow live (Ctrl+C to stop)
agentcore logs runtime --name FoodAgent --since 1h --level error
```

Look for lines like `✅ Loaded 3 food preferences for user: food-lover-001` and `💾 Saved conversation event to memory`.

**Logs in the console:** **CloudWatch → Log groups → `/aws/bedrock-agentcore/runtimes/<runtime-id>-DEFAULT`**. The runtime ID is in `agentcore status`. You can also tail it with the AWS CLI:

```bash
aws logs tail /aws/bedrock-agentcore/runtimes/<runtime-id>-DEFAULT --follow
```

**Traces from the terminal**

```bash
agentcore traces runtime list --name FoodAgent --since 1h
agentcore traces runtime get --help        # download one trace as JSON
```

**Traces and dashboards in the console**

- **CloudWatch → GenAI Observability → Bedrock AgentCore**: per-agent dashboards with sessions, traces, latency, token usage and errors. Click a trace to see each step (model call, `search_food` tool call, memory calls) on a timeline.
- **CloudWatch → Application Signals (APM) → Transaction search**: search raw spans (X-Ray data) by attribute, for example by session ID.
- Traces only show up after step 13 is done, and can take a few minutes to appear.

**Metrics:** **CloudWatch → Metrics → All metrics → Bedrock-AgentCore** (the name may appear as `bedrock-agentcore`) has invocations, latency, errors and throttles for the runtime.

### 18. Change the code or model and redeploy

- **Code change:** edit `food_agent_runtime.py` in the repo, copy it again (`cp ../food_agent_runtime.py app/FoodAgent/main.py`), test with `agentcore dev`, then `agentcore deploy`.
  (Or edit `app/FoodAgent/main.py` directly and copy it back to the repo afterwards. Just keep the two in sync.)
- **New dependency:** add it to `app/FoodAgent/pyproject.toml` (and to the repo's `pyproject.toml` and `requirements.txt`), then `agentcore deploy`.
- **Different model:** open `agentcore/agentcore.json`, change the `MODEL_ID` value under `runtimes[0].envVars`, then `agentcore deploy`. The runtime's IAM role already allows any Bedrock model and inference profile in your account.

---

## Part F: Costs, problems and cleanup

### 19. What costs money

Nothing here has a fixed monthly fee. You pay for use. For a personal project with a few dozen test messages a day, the total is usually a few US dollars a month or less, and new-account credits cover it. Check the pricing pages for current numbers:

| Item | Billed for | Pricing |
|---|---|---|
| Claude Haiku 5.5 | Input and output tokens per request (billed through AWS Marketplace, shows under "Anthropic" on the bill) | <https://aws.amazon.com/bedrock/pricing/> |
| AgentCore Runtime | CPU and memory per second while a session is active; idle waiting for the model is cheaper | <https://aws.amazon.com/bedrock/agentcore/pricing/> |
| AgentCore Memory | Events stored, records extracted by the strategy, and retrieval calls | same page |
| CloudWatch | Log and span ingestion and storage | <https://aws.amazon.com/cloudwatch/pricing/> |
| S3 (CDK bucket) | A few MB of uploaded code zips | cents |

Ways to keep it low:

- Keep the budget alert from step 3.
- The code limits each model reply to 2048 tokens (`MAX_TOKENS`).
- Set a log retention so logs don't pile up forever:

  ```bash
  aws logs put-retention-policy --log-group-name /aws/bedrock-agentcore/runtimes/<runtime-id>-DEFAULT --retention-in-days 7
  ```

- Tear everything down (step 21) when you stop working on the project.
- See actual spend any time in **Billing → Cost Explorer** (group by Service).

### 20. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `aws login` not found | AWS CLI is older than 2.32. Update it (step 5). |
| `aws sts get-caller-identity` shows `root` | You signed in as root. Run `aws login` again and use the IAM user's sign-in URL. |
| `ExpiredToken` / `credentials have expired` | `aws login` sessions last up to 12 hours. Run `aws login` again. |
| `AccessDeniedException` calling the model | The Anthropic form in step 9 isn't submitted yet, or was just submitted (wait a few minutes). Also check you are in a supported region and using the `us.` profile ID, not `anthropic.claude-haiku-5-5` on its own. |
| `ValidationException ... on-demand throughput isn't supported` | You used the bare model ID. Use the inference profile ID `us.anthropic.claude-haiku-5-5`. |
| `ResourceNotFoundException` / model "end of life" | The model was retired. Pick an `ACTIVE` one (step 8) and change `MODEL_ID` (step 18). |
| `INVALID_PAYMENT_INSTRUMENT` or a Marketplace subscription error | The account has no valid card, or is on the Free plan. Add a card / upgrade to the Paid plan (step 1). |
| `agentcore: command not found` | Node's global bin folder isn't on your `PATH`, or the install failed. Re-run `npm install -g @aws/agentcore` and open a new terminal. |
| `agentcore` behaves like the old `configure`/`launch` tool | The deprecated starter toolkit is still installed. `pip uninstall bedrock-agentcore-starter-toolkit`. |
| `agentcore deploy` fails during bootstrap | Your user lacks permissions (needs AdministratorAccess for the first deploy), or credentials expired. |
| Invoke works but logs say `No memory ID set` in AWS | The memory wasn't deployed with the runtime. Check `agentcore status` lists `FoodMemory` as deployed and that `app/FoodAgent/main.py` is the current version of `food_agent_runtime.py`. |
| Agent doesn't remember preferences | Use the same `actor_id` both times; wait 60 seconds for extraction; check `agentcore memory record list` (step 16); search logs for `Error loading preferences`. |
| `AccessDenied` on `RetrieveMemoryRecords` | The namespace in the code and in the memory strategy don't match. Both must be `user/{actorId}/food_preferences`. Redeploy after fixing. |
| `search_food` says "Rate limit reached" | DuckDuckGo throttled the request. Wait a minute and retry. |
| Session ID error on invoke | `--session-id` must be at least 33 characters. Use a UUID (36). |
| No traces in CloudWatch | Step 13 not done, or wait a few minutes. Traces need Transaction Search enabled in the same region. |

### 21. Tear everything down

This deletes the runtime, the memory (including all stored conversations and preferences; this can't be undone) and the IAM role.

```bash
cd aws-ai-agent-deploy/foodagent
agentcore remove all --yes      # empties the project definition (local change only)
agentcore deploy --yes          # applies it: deletes the AgentCore-foodagent stack in AWS
```

**Check:** **CloudFormation → Stacks** no longer lists `AgentCore-foodagent`, and **Amazon Bedrock AgentCore → Runtime** and **Memory** are empty. `agentcore status` shows nothing deployed.

Then tidy up the leftovers:

1. **Log groups** (they are kept after the stack is deleted):

   ```bash
   aws logs describe-log-groups --log-group-name-prefix /aws/bedrock-agentcore --query 'logGroups[].logGroupName'
   aws logs delete-log-group --log-group-name /aws/bedrock-agentcore/runtimes/<runtime-id>-DEFAULT
   ```

2. **Memory left over from the notebook** (`food-agent.ipynb` creates its own `FoodAgentMemory`), if you ran it:

   ```bash
   aws bedrock-agentcore-control list-memories --query 'memories[].id'
   aws bedrock-agentcore-control delete-memory --memory-id <id-from-the-list>
   ```

3. **CDK bootstrap stack** (optional; it costs almost nothing and the next `agentcore deploy` needs it again): in **S3**, empty the bucket named `cdk-hnb659fds-assets-<account>-<region>`, then in **CloudFormation** delete the `CDKToolkit` stack.
4. **Tracing** (optional): Transaction Search only costs money when spans arrive, so leaving it on is fine.
5. **Budget and IAM user:** keep both if you will use the account again. If you are closing the account entirely, do that from **your account name → Account → Close account** while signed in as root.

To deploy again later, re-run steps 11 to 15 (or just `agentcore deploy` if the `foodagent/` folder still has your runtime and memory).

---

## Reference

- AgentCore CLI: <https://github.com/aws/agentcore-cli> (`agentcore --help`, `agentcore <command> --help`)
- AgentCore developer guide: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html>
- AgentCore observability setup: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html>
- Claude Haiku 5.5 on Bedrock (model card): <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html>
- Bedrock model lifecycle (retired models): <https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html>
- Sign in to the AWS CLI with `aws login`: <https://docs.aws.amazon.com/signin/latest/userguide/command-line-sign-in.html>
- AWS Budgets: <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html>
