# issue-timeline

**Know where your project really stands, and what is holding it back.**

issue-timeline turns the issues and pull requests of GitHub, GitLab, Jira and Redmine into one interactive timeline and
a dashboard of the numbers that matter. In a minute you see what moved, what stalled, what blocks the next release and
when it will be done. It runs on your machine or your own server, it is free and open source, and it starts with one
command.

[![npm](https://img.shields.io/npm/v/issue-timeline/beta?label=npm&color=cb3837)](https://www.npmjs.com/package/issue-timeline)
[![docker](https://img.shields.io/badge/docker-system4us%2Fissue--timeline-2496ed)](https://hub.docker.com/r/system4us/issue-timeline)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

```sh
npx issue-timeline@beta
```

It opens in your browser and reads with the `gh` and `glab` sign-ins you already have. No account, nothing to set up.

![The timeline: every issue and pull request as a bar from creation to close or merge](https://raw.githubusercontent.com/system4us/issue-timeline/main/docs/timeline.png)

## Questions it answers

| You want to know | Where you see it |
| --- | --- |
| **Why did the last sprint slip?** | The **timeline**: every issue and pull request as a bar from opened to closed or merged. Quiet stretches collapse, so the week everything stalled stands out. |
| **What is blocking the release?** | **Blockers**, drawn as arrows from native links and from "Depends on #12" in descriptions, with how many issues wait behind each one. |
| **When will this milestone be done?** | The **forecast**: the open work at the pace of the last 8 weeks, and the burndown of a milestone or an epic. |
| **How far along is each epic?** | **Epics** with progress from the real state of every child, not from checkboxes someone forgot to tick. |
| **Are reviews keeping up?** | Days to first review and to merge, PR size against merge time, and **PRs merged without a review**. |
| **Is the flow healthy?** | Cumulative flow, throughput and cycle time, work in progress and its age. |
| **What is rotting in the backlog?** | **Aging issues** (open longer than 85 % of those that closed) and the oldest open ones. |
| **Is the backlog ready to plan?** | **Data quality**: open issues with no assignee, milestone, due date or labels. Fix them all at once with bulk edit. |

Compare milestones, labels, authors or assignees side by side, click any row to filter the whole app by it, and export
the tables to CSV.

![Analysis: progress, throughput, time to close and to merge, PR size against merge time](https://raw.githubusercontent.com/system4us/issue-timeline/main/docs/analysis.png)

## Built for the way your team works

- **Fix the backlog where you find it.** Edit titles, labels, assignees, milestones, due dates, relations and parents
  from the side panel, open new issues, and create a missing label or milestone on the spot. Tick many issues and change
  them in one go. Every change goes to GitHub, GitLab or Redmine first, with your own permissions there.
- **Share exactly what you see.** Filters live in the URL. Save a view (filters, grouping, timeline and dashboard
  layout) under a name, and the whole team opens it from the *Views* menu or a link.
- **See the plan and the code together.** Link a Jira or Redmine project to its GitHub or GitLab repos: the pull
  requests, commits and CI behind each issue show up on it.
- **Watch changes as they happen.** With webhooks, an edit made on GitHub, GitLab or Jira reaches every open page in
  seconds.
- **Ask your AI assistant.** A built-in MCP server lets Claude, Cursor or any MCP client search the backlog, follow
  dependencies and epics, and find the code behind an issue, without spending your API quota.

## Works with

| | Reads | Edits | Live updates |
| --- | --- | --- | --- |
| **GitHub**, and Enterprise Server | Issues, sub-issues, pull requests, reviews, commits, Actions runs | ✓ | Webhook |
| **GitLab**, .com and self-managed | Issues, epics, work items, merge requests, approvals, commits, pipelines | ✓ | Webhook |
| **Jira Cloud** | Issues, history, links, start and due dates | Read-only for now | Webhook |
| **Redmine** | Issues, versions, relations, dates, custom fields | ✓ | Plugin or script |

## Get started in a minute

1. **Sign in to your host's CLI**, if you have not already: `gh auth login` for GitHub, `glab auth login` for GitLab.
   (Or set `GITHUB_TOKEN` / `GITLAB_TOKEN`.)
2. **Run it.** It needs Node.js 18 or newer, only to start the binary:

   ```sh
   npx issue-timeline@beta
   ```

3. **Add a repo** in the page that opens: `owner/repo`, `group/project`, or the URL of a Jira or Redmine project. The
   history loads in the background, in about 20 seconds for a GitHub repo with 300 issues and pull requests.

To keep it running, use `npx issue-timeline@beta --background` (and `stop`), or `npm install -g issue-timeline@beta`.
There are builds for Linux, macOS and Windows. Jira and Redmine need an API key once: see
[Jira and Redmine](docs/trackers.md).

## Run it for your team

```sh
docker run -d --name issue-timeline -p 127.0.0.1:4310:4310 -v issue-timeline-data:/data \
  -e GITHUB_TOKEN=ghp_... -e GITLAB_TOKEN=glpat-... system4us/issue-timeline:beta
```

Put it behind your reverse proxy and your team gets one shared timeline:

- **Everyone signs in with their own account**: *Continue with GitHub* or *Continue with GitLab*, a token, or a
  Redmine key.
- **Everyone sees only what their host lets them see.** Confidential issues, private notes and projects someone is not
  a member of stay hidden from them.
- **Everyone edits with their own role.** Viewers read, editors edit, and admins choose which repos are writable.
- **Every page stays live.** The server can register the GitHub and GitLab webhooks by itself.

The whole setup, with Docker Compose, sign-in apps and webhooks: [Running it for a team](docs/team-server.md).

## Connect your AI assistant

```sh
claude mcp add --transport http issue-timeline http://127.0.0.1:4310/mcp
```

Then ask *"What is blocking the 2.0 milestone?"* or *"Which merge requests implement PROJ-142, and did their pipelines
pass?"*. On a shared server each person creates a read-only token of their own from the app. See
[AI assistants (MCP)](docs/mcp.md).

## Private by design

- **Your data stays with you.** No SaaS, no account, no telemetry: the server talks only to the hosts you add, and
  keeps their data in plain files on your disk.
- **Your credentials stay where they are.** It reads with your `gh` and `glab` sessions and never stores those tokens.
  Redmine and Jira secrets go to the OS keyring when there is one.
- **Read-only until you decide.** A repo is only read until an admin switches it to write mode.
- **Permissions come from your hosts.** On a shared server nobody sees or edits more than their host allows.

## Status

issue-timeline is in **beta**: until `1.0.0`, `npx` needs the `@beta` tag. What is left before it:

- Test on macOS and Windows (the data folder and browser opening are written for them, but nobody has run it there yet).
- Try it against a GitHub Enterprise Server instance.

On your own machine, requests from that machine use your identity without a sign-in, so do not run it on a machine you
share with other users without your own access control.

Next on the roadmap: project and milestone events, velocity per person, and SQLite storage once the JSON files outgrow
it.

## Documentation

- [Features](docs/features.md): every view, widget and filter
- [Configuration](docs/configuration.md): command-line options, credentials, environment variables, data folder and
  the words read in issue bodies
- [Running it for a team](docs/team-server.md): Docker, sign-in with GitHub and GitLab, roles, live updates and webhooks
- [Jira and Redmine](docs/trackers.md): trackers and their linked code repos
- [Editing from the app](docs/editing.md): what can be changed on each host, and bulk edits
- [AI assistants (MCP)](docs/mcp.md): connecting Claude, Cursor and other MCP clients
- [How it works](docs/how-it-works.md): sync, storage, the HTTP API and known limits

## Contributing

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Development happens on
[GitLab](https://gitlab.com/system4us/issue-timeline); the [GitHub repository](https://github.com/system4us/issue-timeline)
is a read-only mirror.

## License

[MIT](LICENSE)
