DevFlow is designed for one user running a local application. Keep the web interface on your own machine. Start with a disposable repository and synthetic Jira data.

## Before connecting a service

- Use credentials scoped to the demo project and repository wherever possible.
- Review which model provider will receive story text, source code and review feedback. Use only data you are authorized to send.
- Choose an explicit app folder such as `app`. A blank folder or `.` can include the repository root.
- Keep remote review requirements and CI checks enabled. Confirm the target repository before starting a run.

## Local settings

The web application uses the OS credential store through `keyring` for secrets. Other settings are saved locally. Terminal users should keep their real `.env` file private and share only placeholder values.

Run history includes operational details. Inspect any exported text, screenshots, Jira attachments or logs before sharing them, even when redaction is enabled.

## If a credential is exposed

Revoke or rotate the credential with its provider. Check relevant activity, replace the local value and test the new connection. Avoid pasting the credential in an issue or pull request.

Follow the project's [security policy](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/SECURITY.md) for responsible reporting. For setup problems, see [[Troubleshooting]].
