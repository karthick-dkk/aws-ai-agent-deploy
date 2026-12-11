# Food Recommendation Agent — AWS Bedrock AgentCore

A GenAI food assistant built with the **Strands Agents** framework and deployed to **Amazon Bedrock AgentCore Runtime**. It searches the web for recipes and restaurants and uses **AgentCore Memory** to remember each user's food preferences (cuisines, allergies, favourites) across sessions.

## Project summary

| Piece | What it does |
|---|---|
| `food_agent_runtime.py` | Production entrypoint. A `BedrockAgentCoreApp` that builds a Strands `Agent` (Claude Haiku 5.5 on Bedrock) with a `search_food` tool (DuckDuckGo via `ddgs`) and a memory hook. |
| `food-agent.ipynb` | Local walkthrough: creates the memory resource, runs the agent, inspects short-term events and long-term preferences, and simulates a new session to prove recall. |
| `requirements.txt` / `pyproject.toml` | `boto3`, `strands-agents`, `strands-agents-tools`, `ddgs`, `bedrock-agentcore` (`pyproject.toml` is what the AgentCore CLI deploys) |

### Architecture diagram

![AWS architecture of the food recommendation agent](docs/architecture.gif)

A vector version is in [`docs/architecture.svg`](docs/architecture.svg).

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

## Deployment

Full step-by-step guide, starting from no AWS account: **[DEPLOYMENT.md](DEPLOYMENT.md)**. It covers the AWS account and CLI setup, Bedrock model access, a local test, deploying with the AgentCore CLI (`agentcore create` / `agentcore deploy`), checking memory across sessions, CloudWatch logs and traces, a budget alert, and teardown.

Short version, once your AWS CLI is signed in and the Anthropic model form is submitted:

```bash
npm install -g @aws/agentcore
agentcore create --name foodagent --skip-git && cd foodagent
agentcore add runtime --name FoodAgent --language python \
  --environment-variables '{"MODEL_ID":"us.anthropic.claude-haiku-5-5"}'
agentcore add memory --name FoodMemory --event-expiry-duration 7 \
  --strategies '[{"type":"USER_PREFERENCE","name":"FoodPreferences","namespaceTemplates":["user/{actorId}/food_preferences"]}]'
cp ../food_agent_runtime.py app/FoodAgent/main.py && cp ../pyproject.toml app/FoodAgent/
agentcore deploy
agentcore invoke --runtime FoodAgent --payload '{"prompt":"I love spicy food","actor_id":"food-lover-001"}'
```

---

## Known issues in the current code

- The runtime keeps one global `agent`, so concurrent requests from different actors in the same container can overwrite each other's state. Fine for a demo, not for multi-tenant production.

## Further ideas

- **AgentCore Identity & Gateway:** the notebook outlines using `@requires_iam_access_token` and Gateway + Cedar policies to govern tool access with JWTs.
- Manage the IAM role, ECR and memory with Terraform for repeatable infra (not included in this repo yet).
