# Food Recommendation Agent (Bedrock AgentCore)

A Strands agent (`food_agent_runtime.py`) deployed to Amazon Bedrock AgentCore Runtime, with
AgentCore Memory for per-user food preferences. `README.md` explains the design;
`DEPLOYMENT.md` is the step-by-step guide and must stay correct for a reader starting from zero.

## Run and check locally

```bash
python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
python food_agent_runtime.py        # serves on :8080; without a memory ID it runs WITHOUT memory (expected)
curl -s localhost:8080/ping
curl -s -X POST localhost:8080/invocations -H 'Content-Type: application/json' \
  -H 'X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: local-session-00000000000000000000000001' \
  -d '{"prompt":"Suggest a quick vegetarian dinner","actor_id":"food-lover-001"}'
python -m py_compile food_agent_runtime.py   # quickest check when no AWS credentials are available
```

There are no automated tests. A local run needs AWS credentials with Bedrock model access.

## Rules

- **Anything that changes AWS needs the owner's go-ahead**: `agentcore deploy`, `agentcore remove`,
  `aws ... delete-*`. Teardown deletes stored memories and cannot be undone. `.claude/settings.json` makes these ask.
- **Dependencies live in two files**: `pyproject.toml` (what the AgentCore CLI deploys) and
  `requirements.txt` (local runs). Change both together.
- **The deployed file is a copy**: DEPLOYMENT.md copies `food_agent_runtime.py` to `app/FoodAgent/main.py`
  in the generated `foodagent/` project. Edit the repo file; never commit `foodagent/`.
- Configuration comes from env vars: `MODEL_ID` (default `us.anthropic.claude-haiku-5-5`), `AWS_REGION`,
  `MAX_TOKENS`, and the memory id (`MEMORY_ID`, or `MEMORY_<NAME>_ID` set by the CLI; see `find_memory_id()`).
- When behaviour or a command changes, update the matching step in `DEPLOYMENT.md` and the short version in `README.md`.

## Known limitation

One global `agent` per container: concurrent requests from different actors can overwrite each
other's state. Fine for the demo; fix it before calling this multi-tenant.
