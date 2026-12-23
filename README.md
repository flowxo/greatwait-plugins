# GreatWait plugins for coding agents

<img src="assets/logo.svg" alt="GreatWait" width="96" />

Ask your agent to schedule a callback to a URL you control, then check what your server returned. [GreatWait](https://greatwait.dev) runs the scheduler and delivers the requests. These plugins add the skill and connect to the hosted MCP server over Streamable HTTP at `https://api.greatwait.dev/mcp`. You don't need to run a server or put an API key in the plugin.

## Start here

You need a GreatWait account and access to a project. For the webhook example, use a public HTTPS URL that accepts a POST. For a [local report](#ask-for-a-report-in-this-conversation), pair your computer instead. Pick one setup method. If you already installed a plugin, go straight to sign-in.

| Client      | Quickstart                                                               | Native plugin                                |
| ----------- | ------------------------------------------------------------------------ | -------------------------------------------- |
| Claude Code | [Connect Claude Code](https://docs.greatwait.dev/guides/mcp#claude-code) | [Plugin commands](#connect-with-claude-code) |
| Codex       | [Connect Codex](https://docs.greatwait.dev/guides/mcp#codex)             | [Plugin commands](#connect-with-codex)       |
| Cursor      | [Connect Cursor](https://docs.greatwait.dev/guides/mcp#cursor)           | [Local plugin](#cursor-local-installation)   |

See also [Replit Agent](https://docs.greatwait.dev/guides/replit), [Gemini CLI](#connect-with-gemini-cli) or [Antigravity CLI](#connect-with-antigravity-cli).

For Claude Code, Codex and Cursor, sign in to GreatWait in your browser. Choose the project you'll use and check the OAuth permissions before you approve. To change projects, reconnect.

By default, your client asks for access to schedules, endpoints and delivery results. It doesn't ask for billing, API keys or members. Check the list before you approve. To choose the access yourself, connect with an API key that has the scopes you pick.

The default OAuth permissions include reading the project and its forecast, changing schedules and endpoints, and requesting redelivery. Your role still applies. An older connection keeps its original permissions until you withdraw access.

If a client asks for more access than you intend, decline. For a narrower key, use the [manual setup in the MCP guide](https://docs.greatwait.dev/guides/mcp). Keep credentials out of chat and shared files.

## Ask for a report in this conversation

> Check the build in 20 minutes and report here. Don’t start another build.

Follow the [CLI quickstart](https://docs.greatwait.dev/guides/cli#check-a-build-later-in-this-conversation) to sign in and pair your Mac. Remote MCP alone cannot wake a terminal. Ask the agent to run `greatwait local doctor` in the conversation before approving a timer.

- With the separate Claude Code monitor or a supported background tool in Claude Code or Cursor CLI, keep working while you wait. A foreground wait occupies the turn and needs your agreement.
- In ordinary Codex, OpenCode or any unverified opening, ask for a receipt and check it later with `greatwait local check <receipt>`. It won’t start a new turn. Terminal support doesn’t imply editor support.

Continuing can use model calls. Closing the conversation ends the follow-up, even if you reopen it. The underlying callback can still be charged at device acceptance. A command approved separately to run unattended still runs. Keep the receipt and check the outcome before trying again.

## Make your first call

Replace the placeholder with your own URL, without passwords or tokens. Start a new session and ask your agent.

```text
Schedule a GreatWait call to <your HTTPS URL> one minute from now, then tell me what it returned.
```

Check the destination and time before approving. Ask for the [delivery attempt](https://docs.greatwait.dev/guides/mcp#your-first-callback) and compare its HTTP status and duration with the POST at your receiver. A schedule ID alone means the call was scheduled.

[Verify the signature](https://docs.greatwait.dev/guides/verify-callbacks) before acting on callbacks. You can also [diagnose failures](https://docs.greatwait.dev/guides/errors-and-retries#finding-out-what-went-wrong), [cancel future calls](https://docs.greatwait.dev/dashboard/schedules#pause-resume-edit-cancel-or-archive) or [forecast upcoming calls](https://docs.greatwait.dev/guides/operations#whats-coming-up).

## Connect with Claude Code

```sh
claude plugin marketplace add flowxo/greatwait-plugins
claude plugin install greatwait@greatwait
claude mcp login plugin:greatwait:greatwait
```

## Connect with Codex

```sh
codex plugin marketplace add flowxo/greatwait-plugins
codex plugin add greatwait@greatwait
codex mcp login greatwait
```

The last command opens your browser to sign in. The
[Claude Code and Codex guide](plugins/greatwait/README.md) covers a first
callback and withdrawing access.

### Update or remove the Claude Code or Codex plugin

To update, run these, then start a new session. Your sign-in stays. The version
changes whenever anything in the plugin does.

```sh
claude plugin marketplace update greatwait
claude plugin update greatwait@greatwait
```

```sh
codex plugin marketplace upgrade greatwait
```

To remove it, cancel the schedules you no longer want, then sign out first,
while your agent still knows the connection.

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

## Connect with Antigravity CLI

Install the plugin directly from this public repository:

```sh
agy plugin install https://github.com/flowxo/greatwait-plugins
```

Run `agy plugin list` to confirm `greatwait` is installed and enabled. Open
Antigravity CLI and use `/mcp` to inspect the GreatWait server. Complete its
OAuth authentication flow only after reviewing the requested permissions and
selecting the intended GreatWait project. The root `plugin.json` identifies the
plugin, and `mcp_config.json` connects to `https://api.greatwait.dev/mcp` using
Antigravity's `serverUrl` setting. No GreatWait key is needed in either file.

Antigravity's free access depends on Google account eligibility and availability.
See its [account requirements](https://www.antigravity.google/docs/faq/) and
[plans](https://www.antigravity.google/docs/plans/).

## Connect with Gemini CLI

Install the extension from this public repository:

```sh
gemini extensions install https://github.com/flowxo/greatwait-plugins
```

Review Gemini CLI's installation prompt. Start or restart Gemini CLI, then use
`/mcp` to see the `greatwait` server. If it asks for authentication, use
`/mcp auth greatwait`. Gemini CLI discovers GreatWait's OAuth service. In
GreatWait, select the project the connection will use and review the requested
permissions before approving. The extension's root `gemini-extension.json`
points to `https://api.greatwait.dev/mcp` with Gemini's `httpUrl` setting.

## Connect with Cursor

1. Install the plugin in Cursor. For a local installation, follow the steps below.
2. Open Cursor's Customize or MCP settings and find the `greatwait` server.
3. Start sign-in. Cursor discovers GreatWait's OAuth service and registers its
   client dynamically. In GreatWait, select the project the connection will use
   and review the requested permissions before approving.
4. Return to Cursor and confirm the server is connected and its tools are visible.

You need a GreatWait account and a project you can access. A connection works in
the project selected during consent. Available tools depend on your role and
permissions.

## Agent skill

Install the GreatWait scheduling skill from this repository with the
[Skills CLI](https://www.skills.sh/docs/cli):

```sh
npx skills add flowxo/greatwait-plugins
```

Select `greatwait` if the CLI asks which skill to install. The skill explains
how to plan an authorized callback, check an actual delivery attempt, and
cancel future work. It does not supply a GreatWait connection or grant access;
connect your agent using the instructions above and review its OAuth
permissions first. The skill is generated from GreatWait's first-party docs
source; [its provenance](skills/greatwait/PROVENANCE.md) records the source
build and the served copy it matches.

## Cursor local installation

Cursor supports local plugins in `~/.cursor/plugins/local`:

```sh
git clone https://github.com/flowxo/greatwait-plugins.git \
  ~/.cursor/plugins/local/greatwait
```

Restart Cursor or run **Developer: Reload Window**, then open **Customize** and
confirm that the plugin's `greatwait` MCP server appears. Team policies may
restrict local plugin imports; a Marketplace installation with the same name
takes precedence over a local copy.

The root `mcp.json` contains only:

```json
{
  "mcpServers": {
    "greatwait": {
      "url": "https://api.greatwait.dev/mcp"
    }
  }
}
```

For manual MCP setup without the plugin, use that entry in your Cursor MCP
configuration. Use one installation method to avoid duplicate server entries.

## Pricing and access

The wrappers are free, with no wrapper surcharge. Normal GreatWait service usage
pricing applies; installing them does not include unlimited service usage.
See [GreatWait](https://greatwait.dev) for current service pricing.

Cancel unwanted schedules first. Removing a plugin leaves existing schedules and authorizations in place. Open [Settings → Access](https://app.greatwait.dev/settings/access), find your client under **Connected applications** and select **Withdraw access**, then **Withdraw it**. For an API key, choose **Revoke** instead.

## Compatibility and updates

Flow XO maintains these integrations and checks the quickstarts when client setup, permissions or tools change. Follow the [plugin update instructions](#update-or-remove-the-claude-code-or-codex-plugin) for Claude Code and Codex. Update a local Cursor checkout with `git pull --ff-only` from its folder, then reload Cursor.

| Client                        | What we checked on staging                                                                                                                                           |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code                   | Plugin sign-in, callback and result in 2.1.353 on 19 Dec 2026. Checked the permissions screen in 2.1.354 on 21 Dec and stopped before approval.                      |
| Codex CLI 0.179.0             | Setup and plugin sign-in, callback and result on 19 Dec 2026. Checked the permissions screen on 21 Dec and stopped before approval.                                  |
| Cursor CLI 2026.12.15-99da7c2 | Sign-in and tool discovery on 21 Dec 2026. An MCP test client used the same approval to schedule and check the callback. This check did not cover the editor plugin. |

## Help

For support or private security reports, email support@greatwait.dev. Leave credentials and request data out of public issues.

- [JavaScript SDK](https://docs.greatwait.dev/guides/javascript) and [CLI](https://docs.greatwait.dev/guides/cli)
- [GreatWait MCP guide](https://docs.greatwait.dev/guides/mcp)
- [Cursor MCP documentation](https://cursor.com/docs/mcp)
- [Cursor local plugin installation](https://cursor.com/docs/plugins#test-plugins-locally)
- [Gemini CLI extension installation](https://geminicli.com/docs/extensions/reference/#install-an-extension)
- [Antigravity CLI plugins](https://www.antigravity.google/docs/plugins?tab=cli)
- [Antigravity MCP configuration](https://www.antigravity.google/docs/mcp)
- [Report a wrapper issue](https://github.com/flowxo/greatwait-plugins/issues)

The [MIT license](LICENSE) covers this wrapper. The hosted service remains
subject to GreatWait's terms and usage pricing. The GreatWait name and logo
remain the property of their owner; the wrapper license grants no trademark
rights. The logo is the official asset from
[greatwait.dev](https://greatwait.dev/brand/icon-primary.svg).
