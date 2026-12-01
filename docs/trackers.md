# Jira and Redmine

Redmine and Jira Cloud are **trackers**: their issues, their dates, their history and their dependencies come in. A
tracker has no code, so it gets pull requests, commits and mentions from the code repos (GitHub, GitLab) **linked** to it.
That puts the plan and the code that delivers it on one timeline.

## Setting it up

1. Store the tracker's secret once: `issue-timeline credentials set redmine-api-key`, or `jira-email` and
   `jira-api-token` (see [Authentication](configuration.md#authentication)).
2. Add the tracker from *Add repository…* and the GitHub or GitLab repo the same way.
3. Open the project selector and pick **Linked code repos…** (it appears while a tracker is the current repo). Check the
   repos and save. Their pull requests and commits join the tracker, and the tracker's issues show them.

## How a pull request or commit names an issue

The issue's key in the title, the branch or the commit messages:

- Jira: the key itself, for example `KAN-12` (the project key of that tracker).
- Redmine: `refs #12`, `fixes #12`, `closes #12` (or `resolves`). A bare `#12` does not count: in a linked repo it means
  the code repo's own number.

Only keys of issues that exist in the tracker link. A commit that names an issue appears in the **Commits** tab with
that issue as a chip. A pull request that names one links to it in the timeline.

## Dates

Each issue shows its due date and its start date when the tracker has them, and an open issue past its due date counts
as overdue (the *Overdue* filter, and the list in *Analysis*).

- Redmine: the issue's start and due dates; the due date of a version is the milestone's date.
- Jira: the due date. The start date is read from the site's **Start date** field (a date field, found by name). A site
  without that field has no start dates: it is added by the Jira administrator.

## Editing

Redmine issues are edited from the app like GitHub and GitLab ones: see [Editing from the app](editing.md). Jira issues
are read-only for now.

## Limits, as they stand

- The first sync of a tracker reads each issue's history with one request per issue. It is slow on large projects, and
  later syncs only read what changed.
- A linked code repo's CI is not shown on the tracker yet.
- Mentions link through the Commits tab and the pull requests. A commit with a mention that is not in any pull request
  does not appear in the issue's own detail.
- Jira has no sign-in yet: on a shared server, a signed-in person does not see Jira projects.
- A Redmine instance other than 5.x and a Jira site other than Cloud (API v3) are untested.
