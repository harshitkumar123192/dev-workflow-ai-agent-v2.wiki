Reviewers make decisions in GitHub or Azure DevOps. DevFlow monitors the remote pull request and uses the result to continue the run.

## Reviewer checklist

- Compare the latest diff with each Jira acceptance criterion.
- Check for unrelated changes, especially configuration and dependency changes.
- Inspect actual test output for the latest commit. An AI assessment is a separate signal.
- Submit a formal review decision. A conversation comment alone may leave the run waiting.

## Request a revision

Give a concrete input, observed result and expected behavior. For the expense tracker, a useful comment is:

> With two expenses stored, requesting `GET /expenses?category=` returns an empty list. Return both expenses for an empty filter and add a regression test for that request.

On GitHub, use **Request changes**. On Azure DevOps, the current adapter recognizes a rejection vote as a request for changes. Review the new commit after the agent pushes the revision.

## Approve and verify

On GitHub, the adapter checks reviews against the current head commit. A review on a previous revision may no longer count. Keep branch rules and required checks enabled at the hosting provider.

PR approval and permission to deploy are separate decisions. Check the downstream environment or pipeline for pending manual approvals.

See [[Agent Workflow]] and [[Testing and Validation]].
