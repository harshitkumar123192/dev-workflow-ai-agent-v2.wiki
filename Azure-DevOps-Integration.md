Use Azure DevOps Git for source control and Azure Pipelines for build and release tracking. The demo uses a manual validation step to illustrate deployment approval.

## Prepare a test repository

Copy the contents of `demo-project/` to the root of a separate Azure Repos Git repository. Create a pipeline using the supplied `azure-pipelines.yml`. Confirm it can run before connecting the agent.

## Connect DevFlow

1. Install the Azure CLI and use **Sign in to Azure** in Settings, or run `az login` locally. Select the identity that has access to the Azure DevOps organization.
2. Choose Azure DevOps as the source control provider. Enter your organization, project and repository.
3. Set the default branch to the actual branch name. For the demo use `main` and app folder `app`.
4. Enter the pipeline's display name. The demo suggests `Workflow Agent Demo`. Match the name you used when creating it.
5. Save and test the connection.

## Validate the handoff

Check the PR in Azure Repos. For changes, leave an actionable comment and use the review decision supported by the integration. After approval and merge, check the pipeline run for that commit. Review the manual validation in the DEV stage separately.

If authentication succeeds but operations fail, check project membership, repository permissions, branch policies and pipeline visibility. Keep the project's review policies in place.

See [[Demo Project]] and [[Troubleshooting]].
