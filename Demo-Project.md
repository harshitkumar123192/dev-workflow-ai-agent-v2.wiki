The [Personal Expense Tracker](https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2/tree/main/demo-project) is a small Flask API with in-memory expenses. Its sample story adds a category filter. It gives reviewers a concrete way to check the agent's changes.

## 1. Prepare the target

Create a separate test repository. Copy the **contents** of `demo-project/` into its root, including `.github/workflows/`, `azure-pipelines.yml` and `app/`. Commit the starter files to the default branch. Follow the demo README for dependencies and run the baseline tests in [[Testing and Validation]].

## 2. Create the story

Use the example in [[Jira Integration]]. Note the assigned story key. Choose either [[GitHub Integration]] or [[Azure DevOps Integration]] and configure a model using [[LLM Configuration]].

## 3. Run and inspect

Start the story from **Run**. Confirm that the PR targets the demo and the diff implements the category filter. Use the demo's existing `POST /expenses` endpoint to add a Food expense and a Travel expense in the same running instance.

| Request | Expected result |
| --- | --- |
| `GET /expenses` | Both entries |
| `GET /expenses?category=Food` | Only the Food entry |
| `GET /expenses?category=` | Both entries |
| `GET /expenses?category=Books` | Empty list |

## 4. Complete the review

If a case fails, request a revision with the exact request and expected result. Verify the latest commit and review its CI results. Approve when satisfied. The demo's DEV approval illustrates a deployment gate without deploying a production service.

Restarting the demo clears its in-memory expenses. Use a fresh copy of the starter branch if you want to repeat the original story after merging.
