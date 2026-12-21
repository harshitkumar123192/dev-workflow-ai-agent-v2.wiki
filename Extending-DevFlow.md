Pick the smallest change that solves the problem. Open a [design issue](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/issues/new) before adding a provider or changing how the agent selects actions.

## Add a model provider

1. Check whether the existing OpenAI-compatible option already supports the endpoint.
2. Inspect `src/llm_client.py` for request construction, token limits and response normalization.
3. Check `src/model_catalog.py` for discovery and `src/settings_store.py` for provider settings.
4. Update connection checks and the web settings form where needed.
5. Add mocked tests for a valid response, unavailable model, missing credentials and an empty response. Keep secrets out of error messages.

## Add a source control provider

Start with the contract and factory in `src/devops.py`. Compare the GitHub and Azure adapters. Document how the new provider represents requested changes, approval, merge commit identity and pipeline completion.

Keep provider-specific API details inside the adapter. Exercise the review loop with mocked data, including a new commit after a requested change and a cancelled run.

## Change the workflow

Trace the decision in `src/agent_core.py`, execution in `src/engine.py` and event presentation in `src/web/app.js` and `src/main.py`. Document transitions that may repeat or stop. Include a test that checks the actions that must never follow a failed step.

Review the [roadmap](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/ROADMAP.md) and [[Contributor Guide]] before opening a PR.
