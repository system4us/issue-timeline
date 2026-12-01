# Editing from the app

A repo starts in read mode. An admin switches it to write mode, and from then on the people its host lets edit can
change issues from issue-timeline. Each change goes to the host first, and the page shows what the host now says.

## Who edits

On this machine, without a sign-in, the local identity (`gh`, `glab` or the stored Redmine key) edits. On a shared
server each person edits with their own sign-in, by the role their host gives them: GitHub admin, maintain, push or
triage; GitLab Developer and up; a Redmine Manager or Developer. See
[Running it for a team](team-server.md#who-may-use-it).

Writes need the app's own header, and the local API refuses writes from any other origin.

## GitHub and GitLab

The detail panel edits title, description, state, labels, assignees and milestone, and GitLab's due date, plus a comment.

Also: **relations** (blocks, blocked by, and relates to on GitLab, which GitHub does not have), the **parent**
(sub-issues on GitHub; on GitLab, a work item's parent, which the plan and the item type must allow), and **New issue**.
GitLab's "blocks" links need a paid plan; the host's own message says so when it is not available.

Pull and merge requests: title, description, state, labels, assignees, milestone, reviewers and draft. GitHub's close
reason and lock, and GitLab's confidential flag, weight, time and notes.

## Redmine

A Redmine issue has an *Edit* button in its panel. The form has the fields of Redmine's own form: title, description,
status, dates, tracker, priority, assignee, version, category, progress, estimated hours, parent, relations (add and
remove), custom fields in the format each one has, and a comment. Also private notes and private issues, watchers, time
entries and files (up to 5 MB each). Only what changed is sent, and the panel reads the issue back from Redmine once it
is saved.

## Many issues at once

In *Analysis*, click a widget to list its issues (the aging ones, the ones missing data, the overdue ones, …), tick the
ones to change, or all of them, and apply one change. It says how many would change before it sends anything (the ones
already that way are skipped), asks to confirm, and reports any that failed.

| Change | GitHub | GitLab | Redmine |
| --- | --- | --- | --- |
| Assign to | ✓ | ✓ | ✓ |
| Set milestone | ✓ | ✓ | ✓ (version) |
| Add or remove a label | ✓ | ✓ | |
| Set state | ✓ | ✓ | ✓ |
| Set due date | | ✓ | ✓ |

Each issue is sent as its own ordinary edit, so the host's permissions and history see nothing unusual.

## New labels, milestones, versions and categories

The pickers of the edit forms create what is missing: type a label, a milestone, a Redmine version or category that does
not exist yet, and it is created on the host.

## What the host does not keep

Anything a host does not keep (a weight on a free GitLab plan, for example) is reported back as a warning instead of
being shown as saved.
