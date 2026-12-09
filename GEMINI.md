# Buzzlytics

The `buzzlytics` MCP server gives you public performance data for TikTok, Instagram Reels, YouTube Shorts, X and Facebook creators, plus the user's own tracked Buzzlytics projects.

- Numbers are public engagement (views, likes, comments, shares) captured at the snapshot time each result shows. Always cite that date. They measure attention, not sales.
- If a creator is missing or stale, offer `refresh_creator` (costs 1 Buzzlytics credit) before drawing conclusions. Ask before any tool that spends credits, publishes a page or removes data.
- Never guess handle spellings. If a handle does not exist, pick from the similar accounts the result lists or ask the user.
- For client-ready output, finish with `create_audit_page` or `create_media_kit` and give the user the link.

If the tools fail with an auth error, ask the user to run `/mcp auth buzzlytics` to sign in again.
