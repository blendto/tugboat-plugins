# Tugboat

Connect your AI tools to [Tugboat](https://gettugboat.com) and ask about your mobile apps: the
problems and insights Tugboat finds in real user sessions, the session replays behind them, and
the screens, states and components of every build.

## Connect

Tugboat's MCP server is at `https://mcp.gettugboat.com/mcp`. Add it to your AI tool as a remote
MCP server, then sign in with your Tugboat account when prompted. Steps for Claude, Claude Code,
Cursor, VS Code and Codex are in the
[documentation](https://docs.gettugboat.com/docs/connect-an-ai-tool).

## Tools

Every tool but `send_feedback` is read-only, and all of them see only the apps of the organization
you sign in with. `send_feedback` sends the Tugboat team a note about the tools themselves.

| Tool | Description |
| --- | --- |
| `list_apps` | List your organization's apps |
| `search_findings` | Search the problems and insights found in an app's sessions |
| `get_finding` | Get one finding and the observations behind it |
| `search_sessions` | Find an app's sessions by platform, version, time or route |
| `get_session_replay` | Follow one session's events and frames |
| `list_builds` | List an app's mapped builds |
| `search_manifest` | Search a build's journeys, screens, states and components |
| `get_screen` | Get one screen in detail |
| `describe_tugboat_tool` | Explain every field another tool's result can have |
| `send_feedback` | Tell the Tugboat team what went wrong or is missing |

## Links

- [Documentation](https://docs.gettugboat.com/docs/mcp-overview)
- [Support](https://docs.gettugboat.com/docs/support)
- [Privacy policy](https://docs.gettugboat.com/docs/privacy-policy)
- [Terms of service](https://docs.gettugboat.com/docs/terms-of-service)
