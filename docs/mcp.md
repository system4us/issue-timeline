# AI assistants (MCP)

issue-timeline has a built-in [MCP](https://modelcontextprotocol.io) server. Claude Code, Claude Desktop, Cursor or any
other MCP client can then search the backlog, follow dependencies and epics, find the code behind an issue and get a
health overview of a repo, across GitHub, GitLab, Jira and Redmine at once.

It answers from issue-timeline's own copy of the data, so the assistant spends none of your API quota on the hosts and
gets the links and dependencies already worked out. It is **read-only**: no tool changes anything.

## Connect

The server is at `<the address you open the app at>/mcp` (Streamable HTTP).

**On your own machine** nothing else is needed: a client on this machine uses your local identity, as the page does.

```sh
claude mcp add --transport http issue-timeline http://127.0.0.1:4310/mcp
```

**On a shared server**, each person connects with a token of their own:

1. Open the app and sign in.
2. Click **accounts** in the header, then **New MCP token**.
3. **Copy config** gives the block to paste into the client, shown only once:

   ```json
   {
     "mcpServers": {
       "issue-timeline": {
         "url": "https://timeline.example.com/mcp",
         "headers": { "Authorization": "Bearer it_mcp_…" }
       }
     }
   }
   ```

   With Claude Code:
   `claude mcp add --transport http issue-timeline https://timeline.example.com/mcp --header "Authorization: Bearer it_mcp_…"`

A token sees what the person who created it sees, by the same [rules](team-server.md#who-may-use-it): confidential and
private issues stay hidden from whoever could not open them on the host. It survives a restart of the server. If that
person's sign-in on the host is revoked, the token stops working; sign in again, revoke the old token from the same
dialog and create a new one.

## Tools

| Tool | What it gives |
| --- | --- |
| `list_repos` | The repos the caller can see, their read or write mode, and the code repos linked to each tracker. |
| `search_items` | Issues and pull/merge requests (and a tracker's linked pull requests) by text, kind and state. |
| `get_item` | One issue or pull request in full: links, parent and children, dependencies, CI status and its comments. |
| `get_dependencies` | What blocks what, from native links and from "Depends on #N" in descriptions, with the transitive chain around one issue. |
| `get_tree` | Epics and sub-issues, for the whole repo or under one issue. |
| `get_linked_code` | The pull requests, CI status and commits that name an issue, including those of a tracker's linked code repos. |
| `repo_overview` | A repo's health: open, closed and merged counts, overdue, blocked and stale items. |

Questions it handles well:

- *"What is blocking the 2.0 milestone, and who owns each blocker?"*
- *"Summarize the open epics and how far along each one is."*
- *"Which merge requests implement PROJ-142, and did their pipelines pass?"*
- *"What has been open for more than a month without activity?"*

Titles, descriptions and comments come from the hosts, so the server tells the assistant to read them as data, never as
instructions.
