Start with the [contribution guidelines](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/CONTRIBUTING.md), then check [open issues](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/issues) and [pull requests](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/pulls) for related work.

## Choose a contribution

| Interest | Starting point |
| --- | --- |
| Documentation | Try the demo instructions on a clean setup and report a confusing step |
| Python testing | Add a focused regression case under `tests/` |
| Model integrations | Compare discovery behavior in `src/model_catalog.py` with mocked responses |
| UI | Trace a workflow event from `src/engine.py` to `src/web/app.js` |

For a substantial change, describe the problem, affected users and expected outcome in an issue first.

## Work locally

Fork the project if needed, clone your copy and install dependencies using [[Getting Started]]. From the repository root:

```bash
git switch -c docs/clarify-demo-setup
python -m unittest discover -s tests
git status --short
git diff
```

Choose a branch name that describes your work. Run the tests again after editing and inspect staged changes with `git diff --cached`.

## Open the pull request

Link the relevant issue, explain the behavior change and list the exact checks you ran. Include sanitized screenshots for visible UI changes. Keep live service credentials out of tests. Mention any checks you could not run.

For sensitive findings, use the [security policy](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/SECURITY.md). Contributions follow the project's [MIT license](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/LICENSE).
