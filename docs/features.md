# Features

Everything issue-timeline shows, tab by tab. To get it running, see the [README](../README.md).

## Timeline

- Horizontal, draggable timeline with logarithmic zoom and a one-click fit.
- Two time axes: **event order** (every creation, close or merge gets the same width, so nothing is hidden by a long
  quiet period) and **real time**, with idle stretches collapsed into a "N days without activity" marker.
- Open items fade into the present; closed items keep their full length.
- Issue ↔ pull request links, highlighted on hover or selection.
- Filters by text, state, milestone, labels (any or all), authors, assignees, dates, overdue, and linked/unlinked PRs.
- Group rows by milestone, label, author or assignee. The axis adapts to what is on screen.

## Hierarchy and dependencies

- **Epics and children:** native GitHub sub-issues, GitLab epics and parent/child work items, Redmine parent issues,
  Jira parents and subtasks, and the task lists written in epic descriptions. Parents show a `▸closed/total` counter and a progress line; their
  children light up on hover.
- **Blockers:** native relations (GitHub "blocked by / blocks", GitLab issue links "blocks / is blocked by", Redmine and
  Jira relations) and plain-language references in descriptions ("Depends on #N", "Blocked by #N", "Blocks #N",
  "Depende de #N"…). Red arrows for open blockers, grey dashed for resolved ones. The words are a
  [vocabulary](configuration.md#vocabulary) you can extend.
- **Chain analysis:** how many issues are stuck behind each blocker, transitively.

## Analysis

A dashboard of widgets you can arrange, saved with the view. Click a widget to list its issues; from that list,
[edit many at once](editing.md#many-issues-at-once). The lists export to CSV.

- **Progress:** progress by milestone, label, author or assignee, with open, median and p90 close time, merged PRs, open
  without PR, oldest open item and due dates. Click a row to filter the whole app by it. Epics and their children, and
  the blockers with how much waits behind them.
- **Flow:** open issues over time, cumulative flow, issues created and closed per week, PRs opened and merged per week,
  throughput and cycle time, work in progress and its age.
- **Speed:** days to close an issue, days to merge a PR, days from opening to first review, days from first commit to
  merge, PR size against merge time, PRs per person.
- **Risk:** the **forecast** (when the open issues on screen finish at the pace of the last 8 weeks; filter by milestone
  or epic for its burndown), **aging issues** (open longer than 85 % of the issues that closed), the oldest open issues
  and the overdue ones.
- **Hygiene:** **data quality** (open issues missing an assignee, milestone, due date or labels), issues with and
  without a linked PR and PRs merged without a review, labels, and the workflows that are not a PR's CI.

## Commits and CI

- The default branch's commits, tied to issues and PRs by the `#N` in their title, with the files each one changed.
- How each PR was merged (squash, rebase, merge commit) and its CI runs: GitHub Actions runs and GitLab pipelines, plus
  the commits that changed the CI definition.

## Sharing

- Filters live in the URL: copy it, send it, reload it, and your teammate sees exactly what you see.
- **Saved views** keep the filters, grouping, axis, colour, timeline options and dashboard layout under a name, per repo,
  for everyone who can see it. The *Views* menu saves, opens, copies the link of and deletes them.
