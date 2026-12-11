# Deploying the Food Agent to AWS (manual, CLI-only path)

This guide deploys the agent to **Amazon Bedrock AgentCore Runtime** using plain AWS CLI + Docker, with no starter toolkit. It shows every AWS resource that gets created. For the shorter toolkit workflow (`agentcore configure/launch`), see `README.md`.

> Verify CLI flags against `aws bedrock-agentcore-control create-agent-runtime help` for your CLI version; AgentCore is new and parameters change. Not yet tested end to end.

**Resources created:** AgentCore Memory, ECR repository, IAM execution role, AgentCore Runtime (+ CloudWatch log group, auto-created).

## 0. Prerequisites

- AWS CLI v2 (recent version that includes `bedrock-agentcore-control`), authenticated: `aws sts get-caller-identity`
- Docker with buildx (AgentCore Runtime runs **linux/arm64** containers)
- Python 3.10+ for the memory-creation script
- Bedrock console → *Model access* → enable **Claude 3.5 Haiku** (or set another `MODEL_ID`)

```bash
export AWS_REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export REPO=food-agent
export ROLE=FoodAgentRuntimeRole
export MODEL_ID=us.anthropic.claude-3-5-haiku-20241022-v1:0
```

## 1. Create the memory resource

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python - <<'EOF'
from bedrock_agentcore.memory import MemoryClient
from bedrock_agentcore.memory.constants import StrategyType
m = MemoryClient(region_name="us-east-1").create_memory_and_wait(
    name="FoodAgentMemory",
    strategies=[{StrategyType.USER_PREFERENCE.value: {
        "name": "FoodPreferences",
        "description": "Food preferences and dietary restrictions",
        "namespaces": ["user/{actorId}/food_preferences"]}}],
    event_expiry_days=7, max_wait=300, poll_interval=10)
print(m["id"])
EOF
export MEMORY_ID=<printed id>
```

## 2. Create the ECR repository

```bash
aws ecr create-repository --repository-name $REPO --region $AWS_REGION
export IMAGE=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$REPO:latest
```

## 3. Build and push the ARM64 image

Create `Dockerfile` in the repo root:

```dockerfile
FROM --platform=linux/arm64 python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY food_agent_runtime.py .
EXPOSE 8080
CMD ["python", "food_agent_runtime.py"]
```

```bash
aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
docker buildx build --platform linux/arm64 -t $IMAGE --push .
```

## 4. Create the IAM execution role

Trust policy (lets AgentCore assume the role):

```bash
cat > trust.json <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
 "Principal":{"Service":"bedrock-agentcore.amazonaws.com"},
 "Action":"sts:AssumeRole",
 "Condition":{"StringEquals":{"aws:SourceAccount":"$ACCOUNT_ID"}}}]}
EOF
aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
```

Permissions:

```bash
cat > perms.json <<EOF
{"Version":"2012-10-17","Statement":[
 {"Sid":"EcrPull","Effect":"Allow","Action":["ecr:BatchGetImage","ecr:GetDownloadUrlForLayer"],
  "Resource":"arn:aws:ecr:$AWS_REGION:$ACCOUNT_ID:repository/$REPO"},
 {"Sid":"EcrAuth","Effect":"Allow","Action":"ecr:GetAuthorizationToken","Resource":"*"},
 {"Sid":"Logs","Effect":"Allow","Action":["logs:CreateLogGroup","logs:CreateLogStream","logs:PutLogEvents","logs:DescribeLogStreams"],
  "Resource":"arn:aws:logs:$AWS_REGION:$ACCOUNT_ID:log-group:/aws/bedrock-agentcore/runtimes/*"},
 {"Sid":"Model","Effect":"Allow","Action":["bedrock:InvokeModel","bedrock:InvokeModelWithResponseStream"],
  "Resource":["arn:aws:bedrock:*::foundation-model/anthropic.claude-3-5-haiku-20241022-v1:0",
              "arn:aws:bedrock:*:$ACCOUNT_ID:inference-profile/$MODEL_ID"]},
 {"Sid":"Memory","Effect":"Allow","Action":["bedrock-agentcore:CreateEvent","bedrock-agentcore:ListEvents","bedrock-agentcore:GetEvent",
  "bedrock-agentcore:RetrieveMemoryRecords","bedrock-agentcore:ListMemoryRecords","bedrock-agentcore:GetMemory"],
  "Resource":"arn:aws:bedrock-agentcore:$AWS_REGION:$ACCOUNT_ID:memory/$MEMORY_ID"}
]}
EOF
aws iam put-role-policy --role-name $ROLE --policy-name FoodAgentAccess --policy-document file://perms.json
export ROLE_ARN=arn:aws:iam::$ACCOUNT_ID:role/$ROLE
```

Wait ~10 seconds for IAM propagation before the next step.

## 5. Create the AgentCore Runtime

```bash
aws bedrock-agentcore-control create-agent-runtime \
  --region $AWS_REGION \
  --agent-runtime-name food_agent \
  --role-arn $ROLE_ARN \
  --agent-runtime-artifact "containerConfiguration={containerUri=$IMAGE}" \
  --network-configuration networkMode=PUBLIC \
  --environment-variables MEMORY_ID=$MEMORY_ID,MODEL_ID=$MODEL_ID,AWS_REGION=$AWS_REGION
```

Note `agentRuntimeArn` and `agentRuntimeId` from the output, then wait for `READY`:

```bash
export RUNTIME_ID=<agentRuntimeId>
export RUNTIME_ARN=<agentRuntimeArn>
aws bedrock-agentcore-control get-agent-runtime --agent-runtime-id $RUNTIME_ID --region $AWS_REGION --query status
```

## 6. Invoke it

The caller needs `bedrock-agentcore:InvokeAgentRuntime` on the runtime ARN. The session ID must be at least 33 characters.

```bash
python - <<EOF
import boto3, json, uuid
c = boto3.client("bedrock-agentcore", region_name="$AWS_REGION")
def ask(prompt, session):
    r = c.invoke_agent_runtime(
        agentRuntimeArn="$RUNTIME_ARN",
        runtimeSessionId=session,
        payload=json.dumps({"prompt": prompt, "actor_id": "food-lover-001"}))
    return r["response"].read().decode()
print(ask("I love spicy South Indian food and I'm allergic to peanuts", str(uuid.uuid4())+"-aaaa"))
EOF
```

Wait 30-60 seconds for long-term extraction, then call again with a **new** session ID and ask "What should I eat tonight?". The answer should reflect the stored preferences.

## 7. Update after a code change

```bash
docker buildx build --platform linux/arm64 -t $IMAGE --push .
aws bedrock-agentcore-control update-agent-runtime --agent-runtime-id $RUNTIME_ID --region $AWS_REGION \
  --role-arn $ROLE_ARN \
  --agent-runtime-artifact "containerConfiguration={containerUri=$IMAGE}" \
  --network-configuration networkMode=PUBLIC \
  --environment-variables MEMORY_ID=$MEMORY_ID,MODEL_ID=$MODEL_ID,AWS_REGION=$AWS_REGION
```

Prefer an immutable tag (for example a git SHA) over `latest` so updates reliably roll out.

## 8. Logs and troubleshooting

```bash
aws logs tail /aws/bedrock-agentcore/runtimes/$RUNTIME_ID-DEFAULT --follow --region $AWS_REGION
```

| Symptom | Fix |
|---|---|
| Runtime stuck in `CREATE_FAILED` | Image is not arm64, or the role can't pull from ECR. |
| `AccessDenied` on InvokeModel | Enable model access; check the inference-profile ARN in the policy. |
| No preferences recalled | Same `actor_id` required; wait 30-60 s; check the Memory permissions. |
| Invoke fails with session ID error | `runtimeSessionId` must be 33+ characters. |

## 9. Tear down

```bash
aws bedrock-agentcore-control delete-agent-runtime --agent-runtime-id $RUNTIME_ID --region $AWS_REGION
aws ecr delete-repository --repository-name $REPO --force --region $AWS_REGION
aws iam delete-role-policy --role-name $ROLE --policy-name FoodAgentAccess
aws iam delete-role --role-name $ROLE
python -c "from bedrock_agentcore.memory import MemoryClient; MemoryClient(region_name='$AWS_REGION').delete_memory_and_wait(memory_id='$MEMORY_ID')"
```
