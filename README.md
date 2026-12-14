<img src="assets/icon.png" alt="Lokated" width="96" height="96">

# Lokated plugins

Lost and found for hotels, venues and restaurants, from Claude Code, Codex, GitHub Copilot, Gemini CLI or ChatGPT. The plugin adds Lokated's MCP server and two skills:

- `lost-something`, for guests: your agent finds the property, collects the details, checks them with you and reports the lost item. You finish the report on the property's lost and found page, where Lokated emails you a code. You can check on the report, see where a found item is and track the package. Guests don't need an account, and shipping is always paid on lokated.com.
- `run-lost-and-found`, for hotel teams: your agent sees what to pack today, looks up and logs found items, emails guests and answers lost reports. The agent checks with you before anything emails a guest.

## Install

Claude Code:

```sh
claude plugin marketplace add lokatedapp/lokated-plugins
claude plugin install lokated@lokated
```

Codex:

```sh
codex plugin marketplace add lokatedapp/lokated-plugins
```

Then open `/plugins` in Codex, switch to the Lokated marketplace and install Lokated. Start a new session to use Lokated.

GitHub Copilot CLI:

```sh
copilot plugin marketplace add lokatedapp/lokated-plugins
copilot plugin install lokated@lokated
```

VS Code finds plugins you install with Copilot CLI. Without the CLI, run **Chat: Open Customizations**, add the `lokatedapp/lokated-plugins` marketplace under **Browse → Configure Marketplaces**, and install Lokated.

Gemini CLI:

```sh
gemini extensions install https://github.com/lokatedapp/lokated-plugins
```

Antigravity:

```sh
agy plugin install https://github.com/lokatedapp/lokated-plugins/tree/main/antigravity/lokated
```

Hotel teams sign in when the app asks, or with `/mcp auth lokated` in Gemini CLI.

Then ask, for example: "I think I left my charger at The Harbor House last night." or "What do we need to pack today?"

## Only the connector

Claude, ChatGPT and other MCP clients can connect directly, without the skills, at `https://mcp.lokated.com/mcp`. Setup steps for each app are on [lokated.com/mcp](https://www.lokated.com/mcp).

## What's inside

| Path | What the file is |
| --- | --- |
| `plugins/lokated/skills/lost-something/SKILL.md` | How the agent helps a guest report a lost item, check on the report and get the item back |
| `plugins/lokated/skills/run-lost-and-found/SKILL.md` | How the agent helps hotel teams with the Today board, found items, guest emails and lost reports |
| `plugins/lokated/.mcp.json` | The MCP server, for Claude Code |
| `agents/lokated/` | The same plugin in the Agent Plugins format, for Codex and GitHub Copilot, kept apart so the Claude folder holds only Claude's files |
| `antigravity/lokated/` | The same plugin for Antigravity, with its Marketplace page |
| `openai/lokated/` | The ChatGPT app: its listing, OAuth settings, review test cases and `get-started` skill |
| `gemini-extension.json` | The Gemini CLI extension |
| `.claude-plugin/marketplace.json` | The Claude Code and GitHub Copilot marketplace |
| `.agents/plugins/marketplace.json` | The Codex marketplace |
| `registry/server.json` | The server's entry in the [MCP Registry](https://registry.modelcontextprotocol.io) |

## Tools

For guests, with no sign-in:

| Tool | What the tool does |
| --- | --- |
| `list_lost_and_found_pages` | Finds whether a hotel, venue or restaurant takes lost item reports through Lokated |
| `create_lost_item_report` | Checks the details and returns the property's lost and found page with the form filled in, where the guest sends the report |
| `send_guest_lost_report_status_email` | Emails the guest the latest on their lost item reports, at the email they reported with |
| `send_guest_item_status_email` | Sends the item found email again, where the guest chooses shipping and pays on lokated.com |
| `send_guest_shipment_status_email` | Sends the shipping email again with the tracking link |

For hotel teams, with sign-in:

| Tool | What the tool does |
| --- | --- |
| `list_businesses` | The properties the app can work in, with each one's plan |
| `get_today` | The Today board: items to pack, waiting on guests, with UPS and returned this month |
| `list_items`, `get_item` | Found items, and everything about one item: the guest, shipment, history and messages |
| `create_item` | Logs a found item. With a guest email, Lokated emails the guest. Lokated+ |
| `update_item` | Fixes an item's details or adds the guest. A new guest email emails the guest. Lokated+ |
| `create_item_message` | Emails the guest about the item. Replies come back to the item. Lokated+ |
| `list_lost_reports`, `get_lost_report` | Guests' lost reports, and one report with the found items that might match. Lokated+ |
| `confirm_lost_report_match` | Confirms a found item is the guest's, which emails the guest. Lokated+ |
| `dismiss_lost_report` | Tells the guest the team looked and didn't find the item. Lokated+ |
| `get_account` | Who is signed in, and the permissions they gave the app |

Permissions: `items:read` (found items, the Today board and your numbers), `items:write` (log and update found items), `messages:send` (email guests about their items), `reports:read` (see guests' lost reports) and `reports:write` (confirm matches and mark reports not found, which emails the guest). When you sign in, you choose which properties the app can use.

Nothing reaches a guest without your say-so: the agent confirms every email to a guest first. On the Free plan, the app can read but not log items, email guests or answer lost reports. Guests always choose shipping and pay on lokated.com, never in the chat.

## Privacy and support

- Privacy policy: [lokated.com/legal/privacy](https://www.lokated.com/legal/privacy)
- Terms: [lokated.com/legal/terms](https://www.lokated.com/legal/terms)
- Support: [support@lokated.com](mailto:support@lokated.com)

## Publishing

Every change is a release. In the same commit, bump `version` in all of these together:

- `plugins/lokated/.claude-plugin/plugin.json`
- `agents/lokated/plugin.json`
- `openai/lokated/plugin.json`
- `gemini-extension.json`
- `registry/server.json`, with the server's version

An unchanged version keeps people on the old copy.

The server is listed in the MCP Registry as `com.lokated/lokated`. The `com.lokated/*` names are proven with a DNS TXT record on `lokated.com` ([how](https://modelcontextprotocol.io/registry/authentication.md#dns-authentication)). Registry logins expire within minutes, so log in right before publishing:

```sh
mcp-publisher login dns --domain lokated.com --private-key <key>
(cd registry && mcp-publisher publish)
```

To make the key, and the `v=MCPv1` TXT record to add on `lokated.com`:

```sh
openssl genpkey -algorithm Ed25519 -out key.pem
echo "v=MCPv1; k=ed25519; p=$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"  # the TXT record
openssl pkey -in key.pem -outform DER | tail -c 32 | xxd -p -c 64                                  # the hex key for login
```

## Store listings

- **Claude directory:** the connector and the plugin are both submitted at claude.ai/directory/manage. The directory doesn't render markdown: write plain text, use line breaks for paragraphs and `•` for bullets, and no `**`. The icon is a 512 px PNG, because SVG files are refused from organizations that aren't Verified. The plugin's listing image comes from `icon` in its `plugin.json`; the connector's image comes from its own submission.
- **ChatGPT:** the package is `openai/lokated` zipped. The short description is 30 characters or fewer. The server serves OpenAI's domain token at `/.well-known/openai-apps-challenge`.
- **Links:** always link `www.lokated.com`, never the bare domain, because some fetchers don't follow redirects.
- **Copy:** no em dashes, and no vendor names in anything public.
- **Reviewers:** a hotel admin account on a demo property, with items and a lost report, made only for store review, plus one guest item link. Rotate the password after review.

## License

MIT
