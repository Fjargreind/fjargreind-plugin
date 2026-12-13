# Fjárgreind

Reported figures, disclosures and market data for Icelandic listed companies,
with the source behind every number.

This plugin connects your assistant to the Fjárgreind MCP server at
`https://mcp.fjargreind.is/mcp` and adds two optional skills: one for reading
what the server returns without over-reading it, one for drawing charts and
tables from it in the Fjárgreind style.

Fjárgreind serves data, not advice. It makes no forecasts, price targets or
analyst estimates of its own; it may return the guidance a company itself
published, as that company stated it. Nothing it returns is investment advice.

## What is in it

| Path | What it is |
|---|---|
| `.claude-plugin/plugin.json` | Plugin identity: name, description, author, homepage, icon, privacy policy |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin straight from this repository |
| `.mcp.json` | The connection to `https://mcp.fjargreind.is/mcp` |
| `skills/fjargreind-disclosures/` | How to read a response: pick the tool, read `coverage`, never turn a gap into a zero |
| `skills/fjargreind-charts/` | How to draw a chart or table: palette, series order, number format, source line |

The plugin is packaging only. It has no hooks, scripts or local servers. What
an account may read, and how much, is decided by the server from the
signed-in account; no skill changes that.

## Installing it

In Claude Code:

```sh
/plugin install fjargreind --marketplace Fjargreind/fjargreind-plugin
```

Or from a checkout of this repository:

```sh
claude --plugin-dir .
```

Or connect only the server, without the skills:

```sh
claude mcp add --transport http fjargreind https://mcp.fjargreind.is/mcp
```

## Signing in

The connection uses OAuth. The first time a Fjárgreind tool is needed, a
browser window opens; sign in with your Fjárgreind account. The client stores
its own access token. The plugin supplies no header and no environment
variable. In Claude Code, run `/mcp` to start or repeat the sign-in.

Every Fjárgreind data tool only reads. To stop being asked before each call,
choose **Always allow** for those read tools. Tool names start with
`fjargreind_`.

## Example prompts

- What were Hagar's revenue and EBITDA in each quarter of 2026?
- What did Icelandair say about its outlook in its latest results announcement? Quote the passage.
- How has Festi's share price moved over the last year, and how do its operating margins over the last four reported quarters compare with Hagar's?

## What data it sends

Each tool call sends that call's arguments (for example a company, a metric, a
period or a search phrase) to `https://mcp.fjargreind.is/mcp`, with the access
token from your sign-in. Fjárgreind records each call against your account to
count your allowance. The plugin sends nothing else: no conversation text
beyond the call's arguments, no files and no telemetry of its own. Privacy
policy: https://fjargreind.is/en/privacy.

## Checking it works

Ask for your Fjárgreind usage (`fjargreind_usage`). It uses none of your allowance
and reports it, so a reply checks the connection and the sign-in. Then try one
of the example prompts.

| What you see | What it means |
|---|---|
| `401` | Sign-in is needed or has expired; run `/mcp` |
| `403` | Signed in, but this account is not authorized |
| An empty tool list | Signed in, but MCP access is off for the account |
| Only `fjargreind_usage` listed | Signed in, but no data tool is granted |

## Support

hjalp@fjargreind.is · https://fjargreind.is/en/support

## License

MIT. See `LICENSE`.
