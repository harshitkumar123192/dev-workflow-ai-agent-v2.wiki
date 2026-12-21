A run starts with a Jira story key. The following is the intended delivery path. The engine uses completed actions to guide the next model decision, so the exact sequence can vary.

| Phase | Actions | What to check |
| --- | --- | --- |
| Understand | `load_story`, `analyze_story` | Story title and acceptance criteria |
| Prepare | `create_feature_branch` | Correct remote and base branch |
| Edit | `apply_code_change` | Changed files stay within the intended app folder |
| Assess | `run_tests` | Read the AI assessment and verify with real tests |
| Publish | `commit_and_push`, `create_pr` | Feature branch and PR target |
| Review | `wait_for_review` | Formal reviewer decision |
| Complete | `merge_pr`, `deploy` | Merge commit and pipeline outcome |

## When a reviewer asks for changes

The engine applies the feedback on the existing branch, reassesses the edits and pushes an update for another review. If the first reassessment fails, the engine refreshes the Jira story and retries the assessment. A failed retry stops that path.

## Verify the outcome

Follow the PR and pipeline links. Check the actual merge commit, test output and any environment approval separately. A finished agent run alone cannot establish that a deployment succeeded. Cancelling a run does not undo changes already pushed.

See [[Human-in-the-Loop]] and [[Testing and Validation]].
