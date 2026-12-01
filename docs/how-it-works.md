# How it works

A single Go binary polls GitHub (GraphQL), GitLab (REST), Redmine and Jira every few minutes, or as soon as a
[webhook](team-server.md#live-updates-and-webhooks) says something changed, and keeps one JSON file per repository. The
React frontend is embedded in the binary and served by the same process. The internals are in [server.md](server.md).

## Sync

- **First sync** reads the full history: issues and PRs/MRs with comments, events, commits and reviews/approvals. On
  GitHub the open, closed and merged items are read as parallel chains of pages, so a full read of a repository with
  about 300 issues and PRs takes **about 20 seconds instead of one and a half to two minutes**. GitLab is bound by its
  own rate limits (about seven requests per merge request), and the client waits them out.
- **Later syncs** walk newest-updated first and stop at the first item older than the last sync: usually one or two small
  queries.

## Storage

Storage is atomic: each write goes to a temporary file and is renamed over the old one, so a crash never leaves a
half-written file. The files are easy to back up, inspect and move. An item with its comments and events takes about
3 to 4 KB, so a repository with a thousand of them is a few megabytes. Where they live is in
[Configuration](configuration.md#where-the-data-lives).

**Why JSON and not a database.** The files are small and the time of a sync is spent waiting for the hosts, not writing
to disk, so a database would not make it faster, and a database driver would give up the single dependency-free binary.
If a repository grows so large that rewriting its file hurts, that is the moment to move it.

## HTTP API

- `GET /api/data`: lightweight records, links and sync status
- `GET /api/issues/:n`, `GET /api/pulls/:n`: full record for one item
- `POST /api/sync[?full=1]`: trigger a sync
- `GET /api/events`: what changes in a repo, as server-sent events (see [Live updates](team-server.md#live-updates-and-webhooks))
- `POST /api/webhook`: the one webhook every host posts to
- `/mcp`: the [MCP server](mcp.md) for AI assistants

The full contract is [`api/openapi.yaml`](../api/openapi.yaml), served with its docs at `/api/docs`. Who may call it is
in [Running it for a team](team-server.md#who-may-use-it).

## Known limits

- The interface is in English. Issue bodies are read with the [vocabulary](configuration.md#vocabulary) (English,
  Spanish, Portuguese, French, German by default); another language needs `VOCABULARY_FILE`.
- A dependency written only in a comment is not read.
- Links from commits are read from the title: a "#N" that matches an issue links the commit to it. This is a heuristic.
- A GitLab issue's links are read when the issue is synced. If a link added later does not show after an incremental
  sync, a full sync (`POST /api/sync?full=1`) reads it.
- Hierarchy on GitLab comes from the work items API, so it needs a version that has it.
- The limits of Jira and Redmine are in [their page](trackers.md#limits-as-they-stand).
