# Changelog

All notable changes to the Buzzlytics plugin for Claude. Versions follow `version` in `.claude-plugin/plugin.json`.

## 1.2.0 (2026-12-08)

- Gemini CLI extension: `gemini-extension.json` and `GEMINI.md` at the repo root bundle the hosted MCP server and the 7 skills.
- Install docs for Grok Build, the skills CLI (`npx skills add`), OpenClaw/ClawHub and Qwen Code.

## 1.1.0 (2026-12-01)

- Skill `weekly-content-optimizer`: compares winning vs underperforming posts, reviews transcripts and audience questions, and drafts next week's hooks.
- Skill `breakout-radar`: scans a tracked project for posts outperforming their creator's own median views and unpacks why they spread.
- Skill `creator-cpm-optimizer`: audits campaign payouts by effective CPM, splits rosters into scale/coach/replace tiers, and finds hidden-gem replacements.
- Added `discover_creators` to the documented read tools and linked directly to the live Claude Connector Directory listing (`https://claude.ai/directory/buzzlytics`).

## 1.0.0 (2026-09-30)

First public release.

- Connector: hosted Buzzlytics MCP server at `https://api.buzzlytics.io/mcp` (Streamable HTTP, OAuth sign-in), 10 read tools and 5 additive write tools.
- Skill `audit-prospect`: benchmark a prospect against up to 5 competitors and publish a shareable audit page.
- Skill `renewal-report`: period-over-period project report with an optional live dashboard link.
- Skill `sponsorship-pitch`: pitch built from a creator's own stats, a media kit and a draft outreach email.
- Skill `clipping-payouts`: per-account payout amounts at a per-1,000-views rate plus a leaderboard. Calculates only; never sends money.
