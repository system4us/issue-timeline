# Running it for a team

On your own machine issue-timeline needs no setup: it reads with your `gh` and `glab` sessions. To share it, run it on
a server: people sign in with GitHub, GitLab or Redmine, each one sees only what their own host lets them see, and
webhooks bring every change in seconds.

- [Docker](#docker)
- [Who may use it](#who-may-use-it)
- [Sign-in with GitHub and GitLab](#sign-in-with-github-and-gitlab)
- [Live updates and webhooks](#live-updates-and-webhooks)

Every variable named here is in [Configuration](configuration.md#environment-variables).

## Docker

To keep it running without a terminal, use the container. It needs no Node, and the settings stay in one file:

```sh
cp .env.example .env          # fill in what you use: PUBLIC_URL, the OAuth apps, a GITHUB_TOKEN...
docker compose up -d          # build the image and start it, in the background, restarted after reboots
docker compose logs -f        # the log; the page is at http://127.0.0.1:4310
docker compose exec issue-timeline issue-timeline credentials set redmine-api-key   # secrets, if you use them
```

The image is also published on Docker Hub as `system4us/issue-timeline`.

The data lives in the `issue-timeline-data` volume (`/data` in the container). Inside the container there is no `gh` or
`glab` session, so set `GITHUB_TOKEN` and `GITLAB_TOKEN` in `.env`, or sign in with the OAuth apps. The published port is
on `127.0.0.1` only; to reach the server from other machines, put a reverse proxy in front with `PUBLIC_URL` and
`ALLOWED_HOSTS` set, as in [Sign-in with GitHub and GitLab](#sign-in-with-github-and-gitlab).

## Who may use it

**Who may use the API.** A request from this machine (loopback, with no proxy header) uses the local identity: your
`gh` and `glab` sessions and the stored credentials. Only such a request can add repos, link them, or use the local
identity to edit. Every other request needs a sign-in. A reverse proxy on the same machine must send `X-Forwarded-For`
(or `Forwarded` / `X-Real-IP`): without it, every request through the proxy looks like it comes from this machine. Any
other user account on this machine can also reach the loopback port, so do not run the server on a shared machine
without your own access control. The `Host` header must name this server (a loopback name, the bind address, this
machine's names and addresses, or `ALLOWED_HOSTS`), which blocks DNS rebinding. Writes also need the app's own header
and an `Origin` that matches the `Host`.

**Signing in and roles.** Each person signs in on the host of the repo they have open, from the *Sign in* button in
the header: on GitHub and GitLab with *Continue with GitHub/GitLab* when the server has an app there (see
[Sign-in with GitHub and GitLab](#sign-in-with-github-and-gitlab)), or with a pasted personal access token; on Redmine
with their API key. The button is not shown for a Jira repo (no sign-in yet). Only the sites this server reads are
accepted, and the key or token is checked there. It is kept with the session, in `sessions.json` in the data folder
(readable only by the server's user), so a restart does not sign anyone out. A session ends after `SESSION_IDLE_HOURS`
without use or `SESSION_MAX_DAYS` after the sign-in. A signed-in
person only sees the repos their own host gives them a role in, read again every few minutes. That role also decides
what they may edit:

- **admin**: a Redmine administrator, a GitHub repo admin, a GitLab Owner. An admin may also switch the repo between
  read and write mode.
- **editor**: a Redmine member whose role is Manager or Developer (the default; set `{"editor": [...]}` in
  `roles.json` in the data folder), GitHub maintain, push or triage, GitLab Developer and up.
- **viewer**: any other member. Not a member: the repo is not shown.

Jira has no sign-in yet, so a signed-in person does not see Jira projects. A tracker's linked code repos only show up
for someone who may see them as well.

**What each person may see.** The records come from the sync, which reads with the server's own identity, so each
route filters them by what the person's own credential could read: GitLab confidential issues and internal notes,
Redmine private issues and private notes, and the code of a project a GitLab Guest cannot read, are hidden from whoever
could not open them on the host. The live updates follow the same rule (see [server.md](server.md)).

The same rules apply to AI assistants: an [MCP token](mcp.md) sees what the person who created it sees.

## Sign-in with GitHub and GitLab

With an app registered on the host, people sign in on the host's own page (*Continue with GitHub*, *Continue with
GitLab*) instead of pasting a token. The server sends them there with a random state and a PKCE challenge, takes them
back at `<PUBLIC_URL>/api/oauth/<github|gitlab>/callback`, and keeps their token with the session. A token that
expires (GitLab's after two hours, a GitHub App's after eight) is renewed by the server before it does. Without an app,
the dialog asks for a personal access token, as before.

Set `PUBLIC_URL` to the address people open the app at (it must be in `ALLOWED_HOSTS` when it is not this machine): the
callback URL registered on the host must match it exactly.

### GitHub: a GitHub App (recommended)

A GitHub App's token can do only what the app's permissions allow, and only on the repos it is installed on. The same
app can also send the [webhook](#live-updates-and-webhooks) of every one of those repos.

1. **Settings → Developer settings → GitHub Apps → New GitHub App** (on your account, or on the organization:
   *Organization settings → Developer settings*).
2. **GitHub App name**: anything, for example `issue-timeline (acme)`. **Homepage URL**: your `PUBLIC_URL`.
3. **Callback URL**: `https://timeline.example.com/api/oauth/github/callback`. Leave *Expire user authorization tokens*
   on (the server renews them). Leave *Request user authorization (OAuth) during installation* off.
4. **Webhook**: on, with **Webhook URL** `https://timeline.example.com/api/webhook` and **Webhook secret** your
   `WEBHOOK_SECRET`; or off, if you set the webhooks per repo instead.
5. **Repository permissions**: *Issues* read and write, *Pull requests* read and write, *Contents* read, *Metadata*
   read (always on), *Actions* read (for CI). Read only, if no one edits from the app. **Account permissions**: none.
6. **Subscribe to events** (when the webhook is on): *Issues*, *Issue comment*, *Pull request*, *Pull request review*,
   *Pull request review comment*, *Push*, *Workflow run*.
7. **Where can this GitHub App be installed?** *Only on this account*. Create it.
8. On the app's page: copy the **Client ID**, and **Generate a new client secret**.
9. **Install App** → install it on the repos (or all repos) the server reads. A person signs in only through repos the
   app is installed on, and still only sees what their own role there allows.

```sh
GITHUB_OAUTH_CLIENT_ID=Iv23li… GITHUB_OAUTH_CLIENT_SECRET=… PUBLIC_URL=https://timeline.example.com npx issue-timeline@beta
```

**Or an OAuth App** (simpler, broader): *Settings → Developer settings → OAuth Apps → New OAuth App*, with the same
**Authorization callback URL**. Its token gets the `repo` scope (`GITHUB_OAUTH_SCOPES`), which reaches every repo the
person can, and does not expire. On GitHub Enterprise Server the steps are the same on your instance, with `GITHUB_HOST`
set.

### GitLab: an application

1. **User settings → Applications** (or a group's *Settings → Applications*, or *Admin → Applications* on a
   self-managed instance) → **Add new application**.
2. **Name**: `issue-timeline`. **Redirect URI**: `https://timeline.example.com/api/oauth/gitlab/callback`.
3. **Confidential**: on. **Scopes**: `api` (reading and editing; the server asks for it, `GITLAB_OAUTH_SCOPES`), or
   `read_api` if no one edits from the app.
4. **Save application**, and copy the **Application ID** and the **Secret**.

```sh
GITLAB_OAUTH_CLIENT_ID=… GITLAB_OAUTH_CLIENT_SECRET=… PUBLIC_URL=https://timeline.example.com npx issue-timeline@beta
```

The application is on the instance the repos are on (`GITLAB_OAUTH_URL` when they are on more than one). GitLab's
tokens last two hours; the server renews them with the refresh token GitLab gives, and a renewal that fails signs the
person out.

### Checking it

The *Sign in* dialog of a GitHub or GitLab repo shows *Continue with …* when the app is set up
(`GET /api/sign-in-options` says `"oauth": true`). If the host answers *redirect_uri mismatch*, the callback URL on the
host and `PUBLIC_URL` differ (scheme, host, port, a trailing slash). If the dialog comes back with "the sign-in was
not started in this browser", the browser dropped the `it_oauth` cookie, or more than ten minutes went by on the host's
page.

## Live updates and webhooks

Every open page follows `GET /api/events` (server-sent events): when someone edits a record from the app, when a sync
starts or ends, the server tells the pages open on that repo and they read the data again. The header shows **live**
while the stream is open; if a proxy drops it, the page falls back to reading every 30 seconds and the browser
reconnects on its own. An event names records, never their content, and a person is not told about records they may not
see. A reverse proxy must not buffer `/api/events` (the server sends `X-Accel-Buffering: no` for nginx).

The hosts can tell the server too, so a change made on GitHub or GitLab shows in seconds instead of at the next poll.
There is **one webhook for every host**, at one address, with one secret.

### 1. Turn it on

```sh
export WEBHOOK_SECRET=$(openssl rand -hex 32)   # keep it: every host gets the same one
PUBLIC_URL=https://timeline.example.com ALLOWED_HOSTS=timeline.example.com npx issue-timeline@beta
```

The host must reach the server: give it a public HTTPS address (a reverse proxy, or a tunnel such as `cloudflared` or
`ngrok` for a machine at home), and add that name to `ALLOWED_HOSTS`, or the server refuses the delivery (421). Only
`/api/webhook` needs to be reachable from outside; a proxy can limit the rest to your network.

### 2. Point each host at `https://timeline.example.com/api/webhook`

**GitHub** (per repo, per organization, or once in a [GitHub App](#github-a-github-app-recommended) for every repo it is
installed on):

1. Repo → **Settings → Webhooks → Add webhook** (organization: *Settings → Webhooks*).
2. **Payload URL**: `https://timeline.example.com/api/webhook`. **Content type**: `application/json`.
3. **Secret**: your `WEBHOOK_SECRET`. **SSL verification**: on.
4. **Which events?** *Let me select individual events*: Issues, Issue comments, Pull requests, Pull request reviews,
   Pull request review comments, Pushes, Workflow runs (or *Send me everything*).
5. **Add webhook**. GitHub sends a `ping` at once: *Recent Deliveries* shows it with a 202.

**GitLab** (per project; per group needs GitLab Premium):

1. Project → **Settings → Webhooks → Add new webhook**.
2. **URL**: `https://timeline.example.com/api/webhook`. **Secret token**: your `WEBHOOK_SECRET`.
3. **Trigger**: Push events, Comments, Confidential comments, Issues events, Confidential issues events, Merge request
   events, Pipeline events.
4. **SSL verification**: on. **Add webhook**, then **Test → Issues events**: the answer shows `202`.

**Jira Cloud** (a Jira administrator):

1. **Settings → System → WebHooks → Create a WebHook**.
2. **URL**: `https://timeline.example.com/api/webhook`. **Secret**: your `WEBHOOK_SECRET` (Jira then signs every
   delivery, which the server checks).
3. **Events**: Issue created, updated, deleted; Comment created, updated, deleted; Issue link created and deleted.
   Optionally a JQL filter such as `project = PROJ`.

**Redmine, or anything else**: Redmine has no webhooks of its own. A plugin such as
[redmine_webhook](https://github.com/suer/redmine_webhook) posts to the URL with `?token=<WEBHOOK_SECRET>` (it cannot
set a header; the secret then shows in logs and URLs, so prefer a proxy that adds the header). A script posts:

```sh
curl -X POST https://timeline.example.com/api/webhook \
  -H "X-Issue-Timeline-Token: $WEBHOOK_SECRET" -H "Content-Type: application/json" \
  -d '{"repo": "redmine:https://redmine.example.com/backend"}'
```

The `repo` is the repo key, as `GET /api/repos` lists it: `owner/name`, `gitlab:https://gitlab.com/group/project`,
`redmine:https://redmine.example.com/project`, `jira:https://acme.atlassian.net/PROJ`.

### Registering the webhooks automatically

With `REGISTER_WEBHOOK=true` the server does the GitHub and GitLab steps above by itself, with its own credential
(`GITHUB_TOKEN`, `GITLAB_TOKEN`, or the one `gh` and `glab` hold): when it starts, for every repo, and when a repo is
added. It looks for a webhook that already posts to `<PUBLIC_URL>/api/webhook` and updates it (secret and events), or
creates one; removing a repo from the server removes that webhook. Jira and Redmine are left alone.

It needs three things, and logs what is missing instead of failing:

- `WEBHOOK_SECRET`, the same one every host is signed with.
- A `PUBLIC_URL` the host can reach. `localhost`, private addresses and Tailscale's `100.64.0.0/10` are refused: GitHub and
  GitLab post from their own servers. Use a public name, or a tunnel that exposes only `/api/webhook`.
- A token with **admin rights on the repo** (GitHub: *Webhooks* read and write; GitLab: Maintainer). Without them the
  repo logs `webhook not registered` and keeps working through the poll. On a self-managed GitLab, also allow requests to
  the local network (*Admin → Settings → Network → Outbound requests*) if the server sits on a private address.

### What happens with a delivery

A delivery is only a signal: the server syncs the repo it names about two seconds later (a burst of deliveries is one
sync), with the same code as every sync, and keeps nothing of the payload. The pages open on the repo hear about it
through `/api/events` and read the data again. While a repo's host sends deliveries, the periodic poll (`POLL_MINUTES`)
leaves it alone; if they stop for 30 minutes, the poll comes back on its own.

| The host shows | Why |
| --- | --- |
| `202` | Accepted. `repos` in the answer lists the configured repos it syncs (empty for a ping, or for a repo this server does not read). |
| `401` | The secret does not match, or the delivery is not signed. Paste the same `WEBHOOK_SECRET` on the host. |
| `404` | The server runs without `WEBHOOK_SECRET`. |
| `421` | The address the host used is not in `ALLOWED_HOSTS`. |
| no answer, timeout | The host cannot reach the server: the tunnel or the proxy. |
