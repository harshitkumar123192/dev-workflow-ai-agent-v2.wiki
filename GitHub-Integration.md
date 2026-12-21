Choose GitHub for the repository, pull request and GitHub Actions steps. Start with a disposable copy of the demo and a second person who can review the pull request.

## Configure the demo target

| Setting | Example |
| --- | --- |
| Repository | `YOUR-USER/workflow-agent-demo` |
| Default branch | `main` |
| App folder | `app` |
| Workflow | `demo-ci.yml` |
| Deploy job | `Deploy DEV` |
| Environment used by the demo | `demo-dev` |

These values assume the **contents** of `demo-project/` are at the target repository root. Check that `.github/workflows/demo-ci.yml` was copied, including the hidden directory.

1. Select GitHub under **Settings** and configure a token scoped to the target repository. The agent needs to read and push code, work with pull requests and read workflow status.
2. Save and test. Verify the remote repository and branch before starting.
3. Enable Actions for the target repository and check the demo environment's approval settings. Configure deployment reviewers if your environment supports them.

## Review a run

Use a separate reviewer account for PR approval. Inspect the latest diff, test checks and requested changes. After merge, find the workflow run for the merge commit. The demo deployment job simulates a release gate.

If the PR exists but the workflow does not run, check workflow enablement, event filters and the actual branch name. See [[Human-in-the-Loop]].
