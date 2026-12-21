DevFlow reads a Jira Cloud story by key. Choose a test project where the configured account can view the story and where uploading assessment reports is appropriate.

## Connect Jira Cloud

1. In **Settings**, enter the Jira site URL, such as `https://your-team.atlassian.net`. Leave off the board or issue path.
2. Enter the Atlassian account email and API token.
3. Save and test the connection. Confirm that the same account can open the issue in Jira.
4. In **Run**, use the actual issue key, such as `DEMO-1`. Jira assigns the number when you create the story.

## Example story for the expense tracker

**Summary** — Filter expenses by category.

**User story** — As a user reviewing spending, I want to filter the expense list so I can inspect one category at a time.

**Acceptance criteria**

- With Food and Travel expenses present, `GET /expenses?category=Food` returns only Food entries.
- With no category or an empty value, the endpoint returns all entries.
- A category with no matches returns an empty list.

Use synthetic examples. Clear expected behavior makes both the generated change and the human review easier to evaluate.

## Troubleshooting

If the story loads but the report upload fails, check issue attachment permissions and site settings separately. Keep a record of the issue key and sanitized error status.

Continue to [[Demo Project]] or [[Troubleshooting]].
