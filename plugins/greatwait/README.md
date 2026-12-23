# GreatWait for Claude Code and Codex

Ask your coding agent to call a URL later, once or on a schedule, and to tell you what came back. This plugin adds the GreatWait skill and connects your agent to GreatWait's hosted MCP server. It runs nothing on your machine and contains no key.

You need a [GreatWait](https://greatwait.dev) account. You can create one while you sign in.

## Install in Claude Code

```sh
claude plugin marketplace add flowxo/greatwait-plugins
claude plugin install greatwait@greatwait
claude mcp login plugin:greatwait:greatwait
```

## Install in Codex

```sh
codex plugin marketplace add flowxo/greatwait-plugins
codex plugin add greatwait@greatwait
codex mcp login greatwait
```

The last command opens your browser. Sign in, choose a project and check the permissions before approving. The connection works in that project only.

By default, your client asks for access to schedules, endpoints and delivery results. It doesn't ask for billing, API keys or members. Check the list before you approve. To choose the access yourself, connect with an API key that has the scopes you pick.

The default OAuth permissions include reading the project and its forecast, changing schedules and endpoints, and requesting redelivery. Your role still applies. An older connection keeps its original permissions until you withdraw access.

For manual setup, API keys and help, see the [Claude Code](https://docs.greatwait.dev/guides/mcp#claude-code) or [Codex](https://docs.greatwait.dev/guides/mcp#codex) quickstart.

If you already ran `greatwait setup-agent`, you have the same connection and the full skill and don't need this plugin.

## Make a first call

Start a new session and ask:

```text
Schedule a GreatWait call to <your HTTPS URL> one minute from now, then tell me what it returned.
```

Use a URL you control, without credentials. Check the destination and time before approving. Ask for the [delivery attempt](https://docs.greatwait.dev/guides/mcp#your-first-callback) to see the HTTP status and duration.

## Ask for a report here

Try “Check the build in 20 minutes and report here. Don’t start another build.” This needs the [local receiver](https://docs.greatwait.dev/guides/cli#check-a-build-later-in-this-conversation). The hosted connection alone cannot wake a terminal. The Claude Code monitor is separate. In ordinary Codex, ask to check the receipt later.

A live report can use model calls and ends when you close the conversation. A separately approved unattended command still runs.

## Update

```sh
claude plugin marketplace update greatwait
claude plugin update greatwait@greatwait
```

```sh
codex plugin marketplace upgrade greatwait
```

Then start a new session. Your sign-in stays. The version changes whenever anything in the plugin does.

## Uninstall

Sign out first, while your agent still knows the connection.

```sh
claude mcp logout plugin:greatwait:greatwait
claude plugin uninstall greatwait@greatwait
claude plugin marketplace remove greatwait
```

```sh
codex mcp logout greatwait
codex plugin remove greatwait@greatwait
codex plugin marketplace remove greatwait
```

Schedules you created keep running. Cancel the ones you no longer want before you uninstall.

## Withdraw access

Uninstalling doesn't end the access you approved. To end it, open [Settings → Access](https://app.greatwait.dev/settings/access), find your agent under **Connected applications**, select **Withdraw access**, then **Withdraw it**. Its next call is refused.

## Help

- [GreatWait documentation](https://docs.greatwait.dev)
- [Privacy](https://greatwait.dev/legal/privacy) and [terms](https://greatwait.dev/legal/terms)
- Support and security reports: support@greatwait.dev

The [MIT license](LICENSE) covers this plugin. The hosted service has its own terms and pricing.
