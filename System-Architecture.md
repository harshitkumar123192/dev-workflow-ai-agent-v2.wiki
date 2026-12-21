DevFlow runs as a local Python application. The web interface and terminal share a workflow engine. Jira supplies requirements, the selected model assists with decisions and edits, and the source control provider handles remote operations.

```mermaid
flowchart TD
    UI["Web UI"] --> API["FastAPI server"]
    API --> E["Workflow engine"]
    CLI["Terminal"] --> E
    E --> D["Action selection"]
    D --> L["Selected model"]
    E --> T["Workflow tools"]
    T --> J["Jira Cloud"]
    T --> G["Local Git working copy"]
    T --> P["DevOps provider"]
    P --> GH["GitHub and Actions"]
    P --> AZ["Azure DevOps and Pipelines"]
```

## Where to read the code

| Responsibility | Files in src |
| --- | --- |
| Web requests and live updates | `server.py`, `web/app.js` |
| Terminal entry point | `main.py` |
| Step execution, cancellation and review retries | `engine.py` |
| Next action and model requests | `agent_core.py`, `llm_client.py` |
| Model discovery and settings | `model_catalog.py`, `settings_store.py` |
| Jira, file edits and assessments | `integrations.py`, `tools.py` |
| Pull requests and pipeline diagnostics | `devops.py`, `devops_github.py`, `devops_azure.py`, `pipeline_diag.py` |
| Background runs and history | `runs.py` |

The web UI receives progress through Server-Sent Events. A run can pause while a reviewer acts in the source control platform. A local interface can still send story text and source code to configured services.

See the [code walkthrough](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/docs/CODE_WALKTHROUGH.md) and [[Agent Workflow]].
