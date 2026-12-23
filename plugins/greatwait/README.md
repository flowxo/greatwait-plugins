# GreatWait for Claude Code and Codex

Ask your coding agent to call a URL later, once or on a schedule, and to tell you what came back. This plugin adds the GreatWait skill and connects your agent to GreatWait's hosted MCP server. It runs nothing on your machine and contains no key.

You need a [GreatWait](https://greatwait.dev) account. You can create one while you sign in.

## Sign in

The steps for each agent, including how to update or remove this plugin, are in the [GreatWait plugins guide](https://github.com/flowxo/greatwait-plugins#readme).

Signing in opens your browser. Sign in, choose a project and check the permissions before approving. The connection works in that project only.

By default, your client asks for access to schedules, endpoints and delivery results. It doesn't ask for billing, API keys or members. Check the list before you approve. To choose the access yourself, connect with an API key that has the scopes you pick.

The default OAuth permissions include reading the project and its forecast, changing schedules and endpoints, and requesting redelivery. Your role still applies. An older connection keeps its original permissions until you withdraw access.

For manual setup, API keys and help, see the [Claude Code](https://docs.greatwait.dev/guides/mcp#claude-code) or [Codex](https://docs.greatwait.dev/guides/mcp#codex) quickstart.

## Make a first call

Start a new session and ask:

```text
Schedule a GreatWait call to <your HTTPS URL> one minute from now, then tell me what it returned.
```

Use a URL you control, without credentials. Check the destination and time before approving. Ask for the [delivery attempt](https://docs.greatwait.dev/guides/mcp#your-first-callback) to see the HTTP status and duration.

## Before you remove it

Schedules you created keep running after the plugin is gone. Cancel the ones you no longer want first.

## Withdraw access

Removing the plugin doesn't end the access you approved. To end it, open [Settings → Access](https://app.greatwait.dev/settings/access), find your agent under **Connected applications**, select **Withdraw access**, then **Withdraw it**. Its next call is refused.

## Help

- [GreatWait documentation](https://docs.greatwait.dev)
- [Privacy](https://greatwait.dev/legal/privacy) and [terms](https://greatwait.dev/legal/terms)
- Support and security reports: support@greatwait.dev

The [MIT license](LICENSE) covers this plugin. The hosted service has its own terms and pricing.
