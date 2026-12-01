# Configuration

Everything issue-timeline can be told: the command line, the repositories, the credentials, the environment variables,
where the data lives and the words it reads in issue bodies. To run it for several people, see
[Running it for a team](team-server.md).

## Command line

```sh
npx issue-timeline@beta              # run in the foreground and open the browser
npx issue-timeline@beta --background # keep running after you close the terminal
npx issue-timeline@beta stop         # stop the background one
npm install -g issue-timeline@beta   # or install it, then: issue-timeline
```

| Option             | What it does                                                            |
| ------------------ | ----------------------------------------------------------------------- |
| `-b`, `--background` | Run detached. Logs go to `issue-timeline.log` in the data folder.     |
| `--no-open`        | Do not open the browser (it is also skipped in CI and without a terminal). |
| `-h`, `--help`     | Show the help.                                                          |

On start it prints where to open it, where the data lives, and which sessions it found:

```
issue-timeline is running
  Open:   http://127.0.0.1:4310
  Repos:  none yet, add one from the page
  Data:   ~/.local/share/issue-timeline
  Auth:   uses your gh and glab sessions (read-only)
          GitHub: gh session
          GitLab: not signed in. Run `glab auth login` or set GITLAB_TOKEN
```

npm installs the build of your platform: Linux, macOS and Windows on x64, Linux and macOS on arm64. It needs Node.js 18
or newer only to start the binary. To build it from source instead (Go 1.26 and Node.js 22), see
[CONTRIBUTING.md](../CONTRIBUTING.md).

## Adding repositories

From the page, pick the provider and type:

- **GitHub:** `owner/repo`, or paste the repository URL.
- **GitLab:** `group/project`, or the full URL of a self-managed instance (`https://gitlab.example.com/group/project`).
- **Redmine (tracker):** the project URL, `https://redmine.example.com/projects/<identifier>`.
- **Jira Cloud (tracker):** the project URL, `https://<site>.atlassian.net/jira/software/projects/<KEY>/board`.

A repository is saved only after the host confirms it exists and your login can read it. Add as many as you want and
switch between them from the header. Jira and Redmine projects can be linked to their code repos: see
[Jira and Redmine](trackers.md).

## Authentication

issue-timeline uses the sessions you already have, so there is nothing to configure for GitHub and GitLab. It reads with
them, writes only to repos you switch to write mode, and never stores those tokens. The Redmine and Jira secrets are the
exception, and they are kept as described below.

- **GitHub:** `gh auth login`, or set `GITHUB_TOKEN`. Private repositories need the `repo` scope.
  For **GitHub Enterprise Server** set `GITHUB_HOST` (for example `github.example.com`), one instance per run.
- **GitLab:** `glab auth login` once per instance, or set `GITLAB_TOKEN` (GitLab.com) / `GITLAB_TOKEN_<HOST>` for a
  self-managed instance, for example `GITLAB_TOKEN_GITLAB_EXAMPLE_COM`. Environment tokens need no CLI, so they work in
  containers and on servers.
- **Redmine and Jira Cloud** keep their secrets in the same place as the CLIs do, with one command per secret:

  ```sh
  issue-timeline credentials set redmine-api-key   # your Redmine API key (My account > API access key)
  issue-timeline credentials set jira-email        # the Atlassian account email
  issue-timeline credentials set jira-api-token    # an API token (id.atlassian.com > Security > API tokens)
  issue-timeline credentials list                  # which are set, and where: never their values
  issue-timeline credentials clear jira-api-token
  issue-timeline credentials set redmine-api-key https://redmine.example.com   # a secret for one site
  ```

  **Each secret belongs to one site.** One set with a site (as in the last line) is only sent to that site. One set
  without a site is bound to the first site it is used with, and is never sent to another one after that: adding a repo
  of another site asks for a secret of its own. `credentials list` shows which site each one is for.

  The value is typed in hidden, or piped on stdin. It never goes in an argument, the shell history or the store. It goes
  to the OS keyring (`secret-tool` on Linux) when there is one; otherwise to `credentials.json` in the data folder,
  readable only by your user. That file is not encrypted, so the keyring is the better place. The environment variables
  `REDMINE_API_KEY`, `JIRA_EMAIL` and `JIRA_API_TOKEN` still work, as a last resort for CI, but they can end up in the
  shell history and in the process list.

## Environment variables

| Variable        | Default                | Purpose                                                           |
| --------------- | ---------------------- | ----------------------------------------------------------------- |
| `PORT`          | `4310`                 | HTTP port                                                         |
| `HOST`          | `127.0.0.1`            | Bind address. Off loopback every request needs a sign-in (see [Running it for a team](team-server.md)). |
| `ALLOWED_HOSTS` | none                   | Extra host names the server answers to (comma-separated), e.g. the name a proxy serves it under. Any other `Host` header is refused. |
| `COOKIE_SECURE` | `0`                    | `1` adds `Secure` to the session cookie (also automatic when a proxy sends `X-Forwarded-Proto: https`). |
| `SESSION_IDLE_HOURS`, `SESSION_MAX_DAYS` | `12`, `7` | A session ends after this long without a request, or this long after the sign-in. |
| `STORE_DIR`     | user data folder       | Where repository data and the repo list are kept (see below)      |
| `POLL_MINUTES`  | `5`                    | Sync interval                                                     |
| `CI_DAYS`       | `90`                   | How many days of CI runs are kept                                 |
| `GITHUB_TOKEN`  | from `gh`              | GitHub token                                                      |
| `GITHUB_HOST`   | `github.com`           | GitHub Enterprise Server host (REST and GraphQL URLs follow)      |
| `GITLAB_TOKEN`  | from `glab`            | GitLab.com token. `GITLAB_TOKEN_<HOST>` for other instances.      |
| `VOCABULARY_FILE` | built in             | Your own words for dependencies, fields and CI workflows (see [Vocabulary](#vocabulary)) |
| `REDMINE_API_KEY` | from `credentials`   | Last-resort fallback for Redmine. Prefer `issue-timeline credentials set redmine-api-key`. |
| `JIRA_EMAIL`, `JIRA_API_TOKEN` | from `credentials` | Last-resort fallback for Jira. Prefer `issue-timeline credentials set …`. |
| `PUBLIC_URL`    | from the request       | The address people and hosts reach the server at (`https://timeline.example.com`): the base of the OAuth callback URLs. |
| `GITHUB_OAUTH_CLIENT_ID`, `GITHUB_OAUTH_CLIENT_SECRET` | none | A GitHub App (or OAuth App) for *Continue with GitHub*. See [Sign-in with GitHub and GitLab](team-server.md#sign-in-with-github-and-gitlab). |
| `GITHUB_OAUTH_SCOPES` | `repo` | An OAuth App's scopes (a GitHub App ignores them: its permissions decide). |
| `GITLAB_OAUTH_CLIENT_ID`, `GITLAB_OAUTH_CLIENT_SECRET` | none | A GitLab application for *Continue with GitLab*. |
| `GITLAB_OAUTH_URL` | the repos' instance | The GitLab instance of that application, when the repos are on more than one (`https://gitlab.com` when there is none). |
| `GITLAB_OAUTH_SCOPES` | `api` | The application's scopes: `api` to edit, `read_api` to only read. |
| `WEBHOOK_SECRET` | none | Turns on `POST /api/webhook`, the one webhook every host posts to. See [Live updates and webhooks](team-server.md#live-updates-and-webhooks). |
| `REGISTER_WEBHOOK` | `false` | `true` registers the webhook on each GitHub/GitLab repo by itself, instead of you adding it by hand. Needs `WEBHOOK_SECRET` and a `PUBLIC_URL` the hosts can reach. See [Registering the webhooks automatically](team-server.md#registering-the-webhooks-automatically). |

## Where the data lives

`STORE_DIR` if set; otherwise the `./data` of the current folder if it already holds a repository list; otherwise a
folder of your user: `~/.local/share/issue-timeline` (Linux), `~/Library/Application Support/issue-timeline` (macOS),
`%APPDATA%\issue-timeline` (Windows). Running the command inside a project never drops a data folder in it.

## Vocabulary

Issue bodies say things like "Depends on #12" or "Bloqueado por #9", and "Design: …" or "Diseño: …" lines. Those words
are a list in [`internal/derive/vocabulary.json`](../internal/derive/vocabulary.json), with English, Spanish, Portuguese,
French and German by default. To use your own words, write a JSON file with any of these keys and set `VOCABULARY_FILE`
to its path. Each key you give replaces the default list for that key; the rest keep the defaults.

```json
{
  "blockedBy": ["waits for"],
  "blocks": ["unblocks"],
  "fieldKeys": ["Ticket", "Spec"],
  "ci": { "otherWorkflows": ["nightly", "deploy"] }
}
```

- `blockedBy`: phrases that mean "blocked by / depends on" (the issue is blocked by the number that follows).
- `blocks`: phrases that mean "blocks" (the number that follows is blocked by this issue).
- `fieldKeys`: keys shown as fields of the detail panel.
- `ci.otherWorkflows`: workflows that are not a PR's CI (releases, deploys, docs, ...), matched as whole words.

The same file is used by the frontend, which receives it with the data.
