DevFlow has three distinct sources of validation. Check which one produced a result before relying on it.

| Evidence | What it tells you |
| --- | --- |
| DevFlow unit tests | Whether the agent's own tested behaviors work |
| AI assessment | How the model evaluates the proposed change against the story |
| Target repository tests | How the changed application behaves when its tests execute |

## Run DevFlow's own tests

From the DevFlow repository root, with the environment activated:

```bash
python -m unittest discover -s tests
```

The suite covers areas including action selection, model discovery, pipeline diagnostics, source scope and run history. Keep these tests independent of live service credentials.

## Run the demo tests

From the root of the standalone demo copy, install the dependencies specified in the [demo instructions](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/tree/main/demo-project). With pytest available, run:

```bash
PYTHONPATH=. python -m pytest app/tests -q
```

In PowerShell, set `$env:PYTHONPATH = "."` first and run `python -m pytest app/tests -q`. To validate an agent change, check out the PR revision or inspect CI for that commit.

## Interpret the agent report

In v2.0, `run_tests` asks the model to assess changed files. It does **not** run the target test suite. If generation returns no usable cases, the fallback can label a file-presence check as passed. Treat rows like “File was modified” as unverified behavior, even when the summary is green.

Before approving, inspect the actual test command, exit status and commit. Direct repository test execution is on the [roadmap](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/ROADMAP.md).
