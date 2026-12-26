# Issues

The issue tracker is this repo's GitHub Issues, used through `gh`.

## Write an issue

Title the goal in `GLOSSARY.md` terms. Open the body with the goal, then a done criterion that passes or fails.

## Triage labels

| Role                               | Label             |
| ---------------------------------- | ----------------- |
| The owner has not evaluated it     | `needs-triage`    |
| Waiting on the reporter            | `needs-info`      |
| Specified well enough for an agent | `ready-for-agent` |
| Needs a human                      | `ready-for-human` |
| Will not be done                   | `wontfix`         |

PRs as a request surface: no.

## Wayfinding operations

These commands use the REST API because `gh issue` needs GraphQL, which Claude Code cloud sessions block. `gh` fills in `{owner}` and `{repo}` itself. An `_id` is the database id, not the issue number: read it with `gh api repos/{owner}/{repo}/issues/issue_number --jq .id`.

- Map: one issue labelled `wayfinder:map`.
- Ticket: an issue labelled `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, or `wayfinder:task`, then linked to the map with `gh api repos/{owner}/{repo}/issues/map_number/sub_issues -F sub_issue_id=ticket_id`.
- Create either one: `gh api repos/{owner}/{repo}/issues -f title="ticket title" -F body=@body_file -f "labels[]=wayfinder:grilling"`.
- Blocking: `gh api repos/{owner}/{repo}/issues/ticket_number/dependencies/blocked_by -F issue_id=blocker_id`. Read it with the same path and no `-F`. Remove one with `gh api -X DELETE repos/{owner}/{repo}/issues/ticket_number/dependencies/blocked_by/blocker_id`.
- Order: move a ticket to the place right after another one with `gh api -X PATCH repos/{owner}/{repo}/issues/map_number/sub_issues/priority -F sub_issue_id=ticket_id -F after_id=previous_ticket_id`. A new ticket goes last, so move it when it should come earlier.
- Frontier: the map's open sub-issues with no open blocker and no assignee, first in map order. List them with `gh api --paginate repos/{owner}/{repo}/issues/map_number/sub_issues --jq '.[] | select(.state == "open" and .issue_dependencies_summary.blocked_by == 0 and (.assignees | length) == 0) | [.number, .title] | @tsv'`.
- Claim: `gh api repos/{owner}/{repo}/issues/ticket_number/assignees -f "assignees[]=your_login"`, with the login from `gh api user --jq .login`.
- Resolve: comment the answer with `gh api repos/{owner}/{repo}/issues/ticket_number/comments -F body=@answer_file`, close the issue with `gh api -X PATCH repos/{owner}/{repo}/issues/ticket_number -f state=closed`, and add a one-line pointer to the map's Decisions-so-far.
