<div align="center">

<a href="https://theagentmag.com"><img src="https://raw.githubusercontent.com/Agent-mag/.github/main/profile/agentmag-banner-github.png" alt="Agent Mag" width="100%" /></a>

# Hermes Tweet

**Guide agents through safe Hermes Tweet setup for X/Twitter search, tweet lookup, threads, trends, and gated actions in Hermes Agent.**

Xquik is an independent third-party service. Not affiliated with X Corp.
"Twitter" and "X" are trademarks of X Corp.

[![Browse Skills](https://img.shields.io/badge/Browse_Skills-theagentmag.com/skills-000?style=for-the-badge&logo=google-chrome&logoColor=white)](https://theagentmag.com/skills)
[![Category](https://img.shields.io/badge/Category-Browsing_%26_Search-000?style=for-the-badge)](https://theagentmag.com/skills)
[![Agent Mag](https://img.shields.io/badge/by-Agent_Mag-000?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xMiAyTDIgMjJoMjBMMTIgMnoiLz48L3N2Zz4=)](https://theagentmag.com)

[Browse Skills](https://theagentmag.com/skills) &nbsp;&middot;&nbsp; [Tools](https://theagentmag.com/tools) &nbsp;&middot;&nbsp; [Website](https://theagentmag.com)

</div>

---

## What This Skill Is

**Hermes Tweet** is an installable Agent Mag skill bundle. It gives an AI agent a focused operating prompt for installing, configuring, and safely using the Hermes Tweet plugin with Hermes Agent.

## What It Does

Use this skill when the user wants Hermes Agent to search X/Twitter, read tweets and threads, inspect profile or trend context, run social-listening workflows, generate digests, or enable account actions with explicit approval.

## Install

```bash
npx agentmag add hermes-tweet
```

## What's Included

| File | Purpose |
|------|---------|
| `manifest.json` | Registry metadata, category, compatibility, and tags |
| `prompt.md` | The core instructions that shape agent behavior |
| `tools.json` | Optional tool definitions the skill expects |
| `config.json` | Hermes Tweet install, environment, and safety defaults |

## When To Use It

- Install Hermes Tweet through the Hermes Agent plugin manager.
- Configure `XQUIK_API_KEY` without exposing secrets in prompts or logs.
- Keep X/Twitter action tools disabled by default.
- Use read tools for search, tweet lookup, profiles, threads, trends, monitoring, and digest workflows.
- Enable posting, replying, liking, reposting, following, or unfollowing only after explicit account-owner approval.

## Compatibility

- Hermes Agent
- Claude Code
- Codex
- Cursor

## Setup Notes

- Requires Hermes Agent and the Hermes Tweet plugin.
- Uses the public Hermes Tweet v0.1.8 plugin release.
- Requires `XQUIK_API_KEY` for authenticated read workflows.
- Uses `HERMES_TWEET_ENABLE_ACTIONS=true` only for approved action workflows.
- Stores no credentials in this skill bundle.

## Tooling

- No explicit Agent Mag tool definitions are bundled with this skill.
- The runtime tools are provided by the Hermes Tweet plugin after installation in Hermes Agent.

## Registry Metadata

- **Category:** Browsing & Search
- **License:** MIT
- **Slug:** `hermes-tweet`

## Sources

- [Xquik x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper)
- [Hermes Tweet plugin](https://github.com/Xquik-dev/hermes-tweet)

---

<div align="center">

**Built for the [Agent Mag Skills Registry](https://theagentmag.com/skills)**

[Website](https://theagentmag.com) &nbsp;&middot;&nbsp; [Skills](https://theagentmag.com/skills) &nbsp;&middot;&nbsp; [Tools](https://theagentmag.com/tools) &nbsp;&middot;&nbsp; [GitHub](https://github.com/Agent-mag)

</div>
