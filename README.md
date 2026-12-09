# Buzzlytics plugin for Claude

Buzzlytics tracks public TikTok, Instagram Reels, YouTube Shorts, X, Bluesky, Facebook, Snapchat and Threads creator performance—with zero creator logins required. This plugin connects Claude to your Buzzlytics account and adds seven skills that turn live data into work you can send to a client or act on immediately: prospect audits, renewal reports, sponsorship pitches, clipping payout reports, weekly content optimization, breakout radar, and creator CPM optimization.

You need a Buzzlytics account (free sign-up at https://buzzlytics.io/auth). Some tools need a paid plan or credits, see [Limits](#limits).

## Install

### Claude (web, desktop, mobile, Cowork)

Add Buzzlytics directly from the [Claude Connector Directory](https://claude.ai/directory/buzzlytics) (or open **Settings, Connectors** in Claude, search for **Buzzlytics**, and click **Connect**). The first time Claude uses a Buzzlytics tool it opens a Buzzlytics sign-in page. Sign in, click **Allow**, and you're connected.

To add only the connector without the skills, use **Add custom connector** with the URL `https://api.buzzlytics.io/mcp`.

### Claude Code

Add the Buzzlytics marketplace, then install the plugin:

```text
/plugin marketplace add cvn0va/buzzlytics-claude-plugins
/plugin install buzzlytics@buzzlytics
```

The same from your shell:

```bash
claude plugin marketplace add cvn0va/buzzlytics-claude-plugins
claude plugin install buzzlytics@buzzlytics
```

Run `/mcp` in a session and choose **buzzlytics** to sign in. Skills show up as `/buzzlytics:audit-prospect`, `/buzzlytics:renewal-report`, `/buzzlytics:sponsorship-pitch`, `/buzzlytics:clipping-payouts`, `/buzzlytics:weekly-content-optimizer`, `/buzzlytics:breakout-radar`, and `/buzzlytics:creator-cpm-optimizer`, and Claude also picks them up on its own when your request matches.

Connector only, without the skills:

```bash
claude mcp add --transport http buzzlytics https://api.buzzlytics.io/mcp
```

### Gemini CLI

This repo is a [Gemini CLI extension](https://geminicli.com/docs/extensions/) (`gemini-extension.json` at the root). It installs the 7 skills and the hosted Buzzlytics MCP server.

```bash
gemini extensions install https://github.com/cvn0va/buzzlytics-claude-plugin
```

Gemini CLI opens a browser to sign in to Buzzlytics on first use. Run `/mcp auth buzzlytics` to sign in again.

### Grok Build

Install **buzzlytics** from the xAI plugin marketplace inside Grok Build. Grok Build reads `.grok-plugin/plugin.json` (name, logo), `.mcp.json` and `skills/` in this repo.

### Any agent (skills CLI, OpenClaw, Codex, Cursor and more)

Install the skills with the open [skills CLI](https://skills.sh):

```bash
npx skills add cvn0va/buzzlytics-claude-plugin
```

On OpenClaw, install any of the skills from ClawHub, for example:

```bash
openclaw skills install @cvn0va/buzzlytics-audit-prospect
```

All 7 are published as `buzzlytics-<skill folder>` (for example `buzzlytics-clipping-payouts`).

The skills call the Buzzlytics MCP server, so also add the connector to your agent: URL `https://api.buzzlytics.io/mcp`, transport Streamable HTTP, OAuth sign-in.

### Qwen Code

Qwen Code installs Claude Code marketplaces directly:

```bash
qwen extensions install cvn0va/buzzlytics-claude-plugins:buzzlytics
```

### Try it from a local checkout

```bash
git clone https://github.com/cvn0va/buzzlytics-claude-plugin
claude --plugin-dir ./buzzlytics-claude-plugin
```

Manage or revoke access at any time in Buzzlytics under **Settings, Connections**.

## What's inside

| Component | What it does |
|---|---|
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension manifest and context (same MCP server and skills). |
| `.mcp.json` | Connects to the hosted Buzzlytics MCP server at `https://api.buzzlytics.io/mcp` (Streamable HTTP, OAuth). |
| `skills/audit-prospect` | Audits a prospect brand or creator against up to 5 competitors and publishes a shareable audit page. |
| `skills/renewal-report` | Compares a tracked project's current period with the previous one and shares a live dashboard link. |
| `skills/sponsorship-pitch` | Builds a sponsorship pitch from a creator's own stats, publishes a media kit and drafts the outreach email. |
| `skills/clipping-payouts` | Calculates what each clipper earned at a per-1,000-views rate and ranks the leaderboard. |
| `skills/weekly-content-optimizer` | Compares winners vs flops, reads full transcripts and comment questions, and drafts next week's hooks. |
| `skills/breakout-radar` | Scans a tracked project for recent posts outperforming their creator's own median views and unpacks why they spread. |
| `skills/creator-cpm-optimizer` | Audits campaign payouts by effective CPM, splits the roster into scale/coach/replace, and finds hidden-gem replacements. |

## What the skills do

**Prospect audit** (`audit-prospect`). Try: "Audit @rarebeauty on TikTok against @fentybeauty and @glowrecipe, prepared by Northside Social." Claude pulls the prospect's stats and top posts, compares them with the competitors, drafts a summary and 3 to 6 opportunities for you to review, then publishes a `buzzlytics.io/a/...` audit page.

**Renewal report** (`renewal-report`). Try: "How did my Skincare brands project do this month vs last month?" Claude compares views gained in the window with the previous window of equal length, names the winners and laggards, points to the posts that worked, and can share a live `buzzlytics.io/d/...` dashboard.

**Sponsorship pitch** (`sponsorship-pitch`). Try: "Help me pitch Glossier with my TikTok stats." Claude builds three reasons the brand should care from your own numbers, picks example posts, publishes a media kit with the rates you give it, and drafts an outreach email for you to send.

**Clipping payouts** (`clipping-payouts`). Try: "Who do I owe in my clip campaign for July at $1.50 per 1,000 views?" Claude calculates the amount per account, ranks the leaderboard and flags anything that needs a human check. It never sends money.

**Weekly content optimizer** (`weekly-content-optimizer`). Try: "Compare our winning vs underperforming posts this week and draft 5 hooks for next week." Claude contrasts top and bottom performers, pulls transcript patterns and comment questions, and generates data-backed hooks.

**Breakout radar** (`breakout-radar`). Try: "Scan our roster for any posts beating their creator's normal median views in the last 48 hours." Claude surfaces real outliers and unpacks why they are spreading before the wave peaks.

**Creator CPM optimizer** (`creator-cpm-optimizer`). Try: "Audit our campaign spend by effective CPM and suggest hidden-gem replacements for bottom performers." Claude ranks roster efficiency into scale/coach/replace buckets and scouts outperforming micro-creators.

Every skill cites snapshot dates, never invents numbers or rates, and asks before it spends a credit or publishes a page.

## What the plugin sends and fetches

- It makes no network calls of its own and runs no scripts or hooks.
- Claude calls the Buzzlytics MCP server at `https://api.buzzlytics.io/mcp` over HTTPS, authenticated with an OAuth token issued by Buzzlytics after you sign in.
- Tool calls send the handles, project ids, dates, rates and page text you ask for. Buzzlytics does not receive your conversation.
- Read tools return data already in your Buzzlytics account. `refresh_creator` spends 1 Buzzlytics credit to request an authorized fresh pull of public stats. `create_audit_page`, `create_media_kit` and `share_project_dashboard` publish pages that anyone with the link can view. `track_accounts` adds accounts to a project.

## Tools

Read: `whoami`, `lookup_creator`, `compare_accounts`, `get_top_posts`, `discover_creators`, `list_projects`, `get_project_roster`, `get_project_report`, `get_payout_report`, `get_leaderboard`, `list_triggered_alerts`.

Write: `refresh_creator`, `create_audit_page`, `create_media_kit`, `share_project_dashboard`, `track_accounts`. None of them delete data.

## Limits

- Buzzlytics collects publicly available creator metrics through authorized data access. It never collects private data and never logs in to creators' accounts.
- Numbers are public engagement (views, likes, comments, shares) captured at the snapshot time shown with each result. They are not sales, revenue or audience demographics.
- Payout reports calculate amounts. Buzzlytics never sends money.
- Media kits need a paid Buzzlytics plan. Credits and project limits follow your plan.

## Privacy and support

- Privacy policy: https://buzzlytics.io/privacy-policy
- Terms: https://buzzlytics.io/tos
- Docs and prompt library: https://buzzlytics.io/ai
- Support: https://buzzlytics.io/support or adrian@buzzlytics.io

## Releasing

Run `claude plugin validate .`, bump `version` in `.claude-plugin/plugin.json` and `gemini-extension.json`, add an entry to `CHANGELOG.md`, push to `main`, then publish a GitHub release tagged `vX.Y.Z`. The release republishes the skills to ClawHub (`.github/workflows/clawhub-publish.yml`) and is what the Gemini CLI gallery indexes. Then bump the pinned `sha` in the xAI plugin marketplace.

## License

MIT, see [LICENSE](LICENSE).
