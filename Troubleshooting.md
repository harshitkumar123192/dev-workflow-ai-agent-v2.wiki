Start at the first failed step. Inspect the remote branch, PR and pipeline before retrying a run that may already have created resources.

| Symptom | First check | Next action |
| --- | --- | --- |
| Missing Python module | Active interpreter | Activate the virtual environment and install `requirements.txt` with that interpreter |
| Browser cannot connect | Server terminal | Start `python src/server.py` and open the printed local URL |
| Saved settings differ from .env | Startup method | Update the web Settings page or use the terminal configuration |
| No models listed | Provider URL and credentials | Verify the exact deployed model name and model-list permissions |
| Jira story cannot be read | Site URL and actual key | Open the story as the configured account |
| App folder missing | Target branch layout | Use a path relative to the target repo, such as `app` |
| Waiting for review | Formal decision on latest commit | Ask a separate reviewer to submit the review |
| Merge succeeds but no pipeline appears | Pipeline filters | Check branch triggers, workflow enablement and skip-CI markers |
| Deployment is waiting | Environment gate | Open Actions or Azure Pipelines and review the pending approval |
| Run interrupted after restart | Remote state | Check the last completed operation before starting another run |

## Reporting a reproducible issue

Include the release or commit, OS, Python version, selected providers, failing action, sanitized message, expected behavior and a small example. Remove private URLs, tokens and customer data.

Use [GitHub Issues](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/issues) for reproducible bugs. Follow [SECURITY.md](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/SECURITY.md) for sensitive reports.
