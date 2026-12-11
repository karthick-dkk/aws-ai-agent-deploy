# Food Recommendation Agent — AWS Bedrock AgentCore

A GenAI food assistant built with the **Strands Agents** framework and deployed to **Amazon Bedrock AgentCore Runtime**. It searches the web for recipes and restaurants and uses **AgentCore Memory** to remember each user's food preferences (cuisines, allergies, favourites) across sessions.

## Project summary

| Piece | What it does |
|---|---|
| `food_agent_runtime.py` | Production entrypoint. A `BedrockAgentCoreApp` that builds a Strands `Agent` (Claude 3.5 Haiku on Bedrock) with a `search_food` tool (DuckDuckGo via `ddgs`) and a memory hook. |
| `food-agent.ipynb` | Local walkthrough: creates the memory resource, runs the agent, inspects short-term events and long-term preferences, and simulates a new session to prove recall. |
| `requirements.txt` | `boto3`, `strands-agents`, `strands-agents-tools`, `ddgs`, `bedrock-agentcore` |

### Architecture diagram

A full AWS architecture diagram is in [`docs/architecture.drawio`](docs/architecture.drawio). Open it at [app.diagrams.net](https://app.diagrams.net) (File > Open from > Device) or with the draw.io desktop app / VS Code extension. It shows the build and deploy path (S3, CodeBuild, ECR), the AgentCore Runtime container and its components, Bedrock, AgentCore Memory (short and long term), the DuckDuckGo search tool, and the IAM role, CloudWatch Logs and X-Ray.

### How it works

```
 client ──invoke {prompt, actor_id}──▶ AgentCore Runtime (container running food_agent_runtime.py)
                                          │
        AgentInitializedEvent ──▶ load top-5 prefs from AgentCore Memory
                                  namespace user/{actor_id}/food_preferences
                                  → appended to the system prompt
                                          │
                                  Claude (Bedrock) + search_food tool
                                          │
        AfterInvocationEvent ───▶ save the USER/ASSISTANT turn as a memory event
                                          │
                       AgentCore Memory (USER_PREFERENCE strategy) asynchronously
                       extracts long-term preferences from saved events
```

- **Short-term memory:** raw conversation events per `actor_id` + `session_id`.
- **Long-term memory:** the `USER_PREFERENCE` strategy distils preferences in the background (typically 30–60 s), so a *new* session for the same `actor_id` still knows the user's allergies and tastes.
- `session_id` is supplied by AgentCore Runtime; `actor_id` comes from the request payload (defaults to `default_user`).

---

## Step-by-step deployment guide

### 0. Prerequisites

- An AWS account and an IAM user/role that can create IAM roles, ECR repos, CodeBuild projects, S3 buckets, AgentCore resources and invoke Bedrock (admin or PowerUser for a first run is simplest).
- AWS CLI v2 configured: `aws configure` (or SSO), then verify with `aws sts get-caller-identity`.
- Python 3.10+ (3.11/3.12 recommended).
- **Bedrock model access:** in the AWS console → Bedrock → *Model access*, enable **Anthropic Claude 3.5 Haiku** in your region (the default `us-east-1`). Models can be retired, so if invocation fails with a model error, pick a currently available Claude model/inference profile and set `MODEL_ID` accordingly.
- Region must support AgentCore (e.g. `us-east-1`, `us-west-2`).
- Docker is **not** required: the toolkit builds the container remotely with CodeBuild by default.

### 1. Clone and create a virtual environment

```bash
cd aws-ai-agent-deploy
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install bedrock-agentcore-starter-toolkit      # provides the `agentcore` CLI
agentcore --help                                    # sanity check
```

### 2. Set region and (optionally) test credentials

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION=us-east-1
aws bedrock list-foundation-models --region $AWS_REGION --by-provider anthropic \
  --query 'modelSummaries[].modelId' --output text | tr '\t' '\n' | head
```

### 3. Create the AgentCore Memory resource

The runtime needs a pre-existing memory ID. Create it once (the notebook does this in cell 3; the snippet below is the same thing as a script):

```bash
python - <<'EOF'
from bedrock_agentcore.memory import MemoryClient
from bedrock_agentcore.memory.constants import StrategyType

client = MemoryClient(region_name="us-east-1")
memory = client.create_memory_and_wait(
    name="FoodAgentMemory",
    strategies=[{
        StrategyType.USER_PREFERENCE.value: {
            "name": "FoodPreferences",
            "description": "Food preferences, dietary restrictions, favourite dishes",
            "namespaces": ["user/{actorId}/food_preferences"],
        }
    }],
    description="Memory for food recommendation agent",
    event_expiry_days=7,
    max_wait=300,
    poll_interval=10,
)
print("MEMORY_ID =", memory["id"])
EOF
```

Save the printed ID (looks like `FoodAgentMemory-AbCdEf1234`). If it already exists, find it with:

```bash
aws bedrock-agentcore-control list-memories --region us-east-1 \
  --query 'memories[].id' --output text
```

```bash
export MEMORY_ID=FoodAgentMemory-AbCdEf1234   # <-- your ID
```

> The namespace `user/{actorId}/food_preferences` must match the one used in `food_agent_runtime.py` (`user/<actor_id>/food_preferences`). Don't change one without the other.

### 4. (Optional) Try it locally first

Run the notebook (`jupyter lab food-agent.ipynb`), **or** run the runtime locally:

```bash
MEMORY_ID=$MEMORY_ID MODEL_ID=us.anthropic.claude-3-5-haiku-20241022-v1:0 python food_agent_runtime.py
# in another terminal:
curl -s -X POST http://localhost:8080/invocations \
  -H 'Content-Type: application/json' \
  -H 'X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: local-session-0000000000000000000000001' \
  -d '{"prompt":"I love spicy South Indian food and I am allergic to peanuts","actor_id":"food-lover-001"}'
```

### 5. Configure the deployment

```bash
agentcore configure --entrypoint food_agent_runtime.py --name food_agent --region us-east-1
```

Answer the prompts:
- **Execution role:** accept auto-create (recommended) or supply an existing role ARN.
- **ECR repository:** auto-create.
- **Dependencies file:** `requirements.txt`.
- **Authorization:** IAM (default) unless you need JWT/OAuth.
- **Memory:** choose *no* / skip — we use our own pre-created memory and pass its ID via an env var.

This writes `.bedrock_agentcore.yaml` (add it and the generated `Dockerfile` to `.gitignore` if you don't want them committed).

### 6. Grant the execution role what it needs

If you let the toolkit auto-create the role it covers ECR pull, CloudWatch Logs, X-Ray and Bedrock model invocation. Verify that it can also **use your memory** and **your model**. Attach a least-privilege inline policy (replace the role name from `.bedrock_agentcore.yaml` and your account ID):

```bash
cat > /tmp/food-agent-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InvokeHaiku",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-3-5-haiku-20241022-v1:0",
        "arn:aws:bedrock:*:<ACCOUNT_ID>:inference-profile/us.anthropic.claude-3-5-haiku-20241022-v1:0"
      ]
    },
    {
      "Sid": "AgentCoreMemory",
      "Effect": "Allow",
      "Action": [
        "bedrock-agentcore:CreateEvent",
        "bedrock-agentcore:ListEvents",
        "bedrock-agentcore:GetEvent",
        "bedrock-agentcore:RetrieveMemoryRecords",
        "bedrock-agentcore:ListMemoryRecords",
        "bedrock-agentcore:GetMemory"
      ],
      "Resource": "arn:aws:bedrock-agentcore:us-east-1:<ACCOUNT_ID>:memory/*"
    }
  ]
}
EOF
aws iam put-role-policy --role-name <EXECUTION_ROLE_NAME> \
  --policy-name FoodAgentAccess --policy-document file:///tmp/food-agent-policy.json
```

### 7. Deploy

```bash
agentcore launch --env MEMORY_ID=$MEMORY_ID --env MODEL_ID=us.anthropic.claude-3-5-haiku-20241022-v1:0 --env AWS_REGION=us-east-1
```

This builds the container in CodeBuild, pushes it to ECR and creates/updates the AgentCore Runtime. Wait for `Launch successful` and note the agent ARN. Check status any time:

```bash
agentcore status
```

> `MEMORY_ID` also has a hardcoded fallback in `food_agent_runtime.py` — always pass your own via `--env`.

### 8. Invoke and verify memory

```bash
# Turn 1 — teach it something
agentcore invoke '{"prompt": "I love spicy South Indian food but I am allergic to peanuts", "actor_id": "food-lover-001"}'

# Wait ~60s for long-term extraction, then a fresh session:
agentcore invoke '{"prompt": "What should I eat tonight?", "actor_id": "food-lover-001"}' --session-id "$(uuidgen)-$(uuidgen)"
```

The second answer should respect the peanut allergy and the spicy South Indian preference. Different `actor_id` values get isolated memories.

Inspect what was stored:

```bash
python - <<'EOF'
from bedrock_agentcore.memory import MemoryClient
import os
c = MemoryClient(region_name="us-east-1")
print(c.retrieve_memories(memory_id=os.environ["MEMORY_ID"],
      namespace="user/food-lover-001/food_preferences",
      query="food preferences", top_k=5))
EOF
```

### 9. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `AccessDeniedException` on `InvokeModel` | Model access not enabled, or role policy lacks the inference-profile ARN (step 1 prerequisites / step 6). |
| Logs say "No previous food preferences found" | Long-term extraction takes 30–60 s; or `actor_id` differs between calls; or role lacks `RetrieveMemoryRecords`. |
| `MEMORY_ID` errors / wrong memory used | Pass `--env MEMORY_ID=...` on `agentcore launch`; the code falls back to a hardcoded ID. |
| Search tool returns "Rate limit reached" | DuckDuckGo throttling; retry later. |
| View runtime logs | `aws logs tail /aws/bedrock-agentcore/runtimes/<agent-id>-DEFAULT --follow` (exact group name is shown by `agentcore status`). |
| Re-deploy after code change | Run `agentcore launch` again. |

### 10. Clean up (avoid ongoing charges)

```bash
agentcore destroy                       # runtime, ECR repo, build resources
python - <<'EOF'
from bedrock_agentcore.memory import MemoryClient
import os
MemoryClient(region_name="us-east-1").delete_memory_and_wait(memory_id=os.environ["MEMORY_ID"])
EOF
```

Also delete the auto-created IAM execution role and CodeBuild S3 bucket if you no longer need them.

---

## Known issues in the current code

_Full AWS deployment walkthrough (manual ECR + IAM + AWS CLI path): see [DEPLOYMENT.md](DEPLOYMENT.md)._


- The runtime keeps one global `agent`, so concurrent requests from different actors in the same container can overwrite each other's state. Fine for a demo, not for multi-tenant production.
- A default `MEMORY_ID` value is hardcoded as a fallback.

## Further ideas

- **AgentCore Identity & Gateway:** the notebook outlines using `@requires_iam_access_token` and Gateway + Cedar policies to govern tool access with JWTs.
- Manage the IAM role, ECR and memory with Terraform for repeatable infra (not included in this repo yet).
