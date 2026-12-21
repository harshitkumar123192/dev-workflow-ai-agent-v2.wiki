Choose one model provider per run in **Settings**. Model availability depends on your account and endpoint. Choose a model that can follow structured JSON instructions and handle the size of your sample project.

| Provider | Have ready |
| --- | --- |
| Databricks | Workspace URL, access token and serving endpoint name |
| Azure OpenAI | Resource endpoint, deployment name and credentials |
| OpenAI | API key and accessible model ID |
| Anthropic | API key and Claude model ID |
| Gemini | Google API key and a model supporting content generation |
| OpenRouter | API key and provider-qualified model ID |
| Ollama | Running local service and an installed model |
| OpenAI-compatible | Compatible base URL, model ID and authentication if required |

## Check the connection

1. Select a provider and enter its connection details. Keep secrets out of screenshots.
2. Use model discovery where available, or enter the exact model identifier. A deployment name can differ from its underlying model name.
3. Save and test the configuration. If discovery succeeds but generation fails, verify inference access and model limits.

## Terminal configuration

Use the [environment template](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/.env.example) as a reference for the terminal entry point, `python src/main.py`. The web interface uses saved settings by default. Changing a local `.env` file alone may have no effect on the web app.

Setting `USE_LLM=false` selects a fixed action sequence. Code generation still needs a model. Ollama can handle inference locally, while Jira and remote repository operations still need connectivity.
