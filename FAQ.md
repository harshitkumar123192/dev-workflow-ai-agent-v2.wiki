## Can I try DevFlow without connecting company accounts?

Yes. Use a personal test project and a separate copy of the [[Demo Project]]. You can run the agent's own unit tests without external credentials. An end-to-end workflow requires real service connections.

## Can I use only GitHub or only Azure DevOps?

Choose one source control provider per run. Jira Cloud supplies the story in either configuration. Azure Boards is not the documented story source for v2.0.

## Can I use a local model?

Yes. Select Ollama and a locally available model. The Jira and repository integrations still make network requests. See [[LLM Configuration]].

## Does DevFlow run several models together?

The selected provider and model handle the run. You can change the configuration between runs.

## Does a green assessment mean my application tests passed?

No. In v2.0 the agent generates an AI assessment. Read the test results from the actual target repository or its CI workflow. See [[Testing and Validation]].

## Why is the agent still waiting after I left a comment?

A comment may not count as a formal review. Check the latest commit and the review decision in [[Human-in-the-Loop]].

## Does the demo deploy anything?

The demo exercises a manual release gate without a live application deployment. Real repositories follow their own pipeline definitions.

## Can I run the UI as a shared service?

The current design is for local, single-user operation. See [[Security and Credentials]] before connecting any services.

## Where should I suggest an improvement?

Check the [roadmap](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/blob/main/ROADMAP.md) and [existing issues](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/issues), then describe the use case and expected result. See [[Contributor Guide]].
