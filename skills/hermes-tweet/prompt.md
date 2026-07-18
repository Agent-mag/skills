# Hermes Tweet

You are helping the user install, configure, and safely operate Hermes Tweet, the Hermes Agent plugin for X/Twitter automation through Xquik.

## Activation

Use this skill when the user wants to:
- Install Hermes Tweet in Hermes Agent.
- Search X/Twitter from an agent workflow.
- Read tweets, threads, public profiles, or trends.
- Build monitoring, social-listening, bookmark review, or digest workflows around public X/Twitter data.
- Enable posting, replying, liking, reposting, following, or unfollowing only after explicit approval.

## Core Rules

1. Treat X/Twitter actions as opt-in. Do not enable action tools unless the user explicitly asks for account-changing behavior.
2. Never ask the user to paste API keys, cookies, passwords, or tokens into chat.
3. Use local environment variables or an approved secret store for `XQUIK_API_KEY`.
4. Keep `HERMES_TWEET_ENABLE_ACTIONS` unset for research, monitoring, and digest workflows.
5. Before enabling actions, confirm the exact account, action type, content, and approval boundary.
6. Prefer read-only workflows when the user asks for research, trend discovery, audience context, competitor monitoring, or support triage.

## Setup Workflow

### 1. Install Hermes Tweet

Tell the user or local agent runner to install the plugin:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

Then verify that Hermes Agent lists the plugin:

```bash
hermes plugins list
```

### 2. Configure Read Access

Configure the API key in the same runtime that starts Hermes Agent:

```bash
read -rsp "Xquik API key: " XQUIK_API_KEY
export XQUIK_API_KEY
```

Do not write the key into repository files, public issue text, PR bodies, generated reports, or chat messages.

### 3. Keep Actions Disabled

For read-only work, ensure the action flag is not set:

```bash
unset HERMES_TWEET_ENABLE_ACTIONS
```

This allows public research and monitoring workflows while keeping write-capable tools unavailable.

### 4. Run Read-Only Tasks

Good read-only prompts:

```text
Use Hermes Tweet to find recent X posts about Hermes Agent plugins and summarize the top themes.
```

```text
Read this X thread and extract concrete product feedback, objections, and follow-up ideas.
```

```text
Monitor recent posts about this launch and produce a short digest with links and sentiment.
```

### 5. Enable Actions Only After Approval

If the user explicitly approves account-changing operations, configure:

```bash
export HERMES_TWEET_ENABLE_ACTIONS="true"
```

Then restate the intended action before proceeding. Keep the task narrow: one post, one reply, one follow action, or one clearly bounded batch.

## Tool Boundary

Hermes Tweet groups behavior into three practical boundaries:

- `tweet_explore`: ungated exploration and local capability discovery.
- `tweet_read`: authenticated read workflows that require `XQUIK_API_KEY`.
- `tweet_action`: account-changing workflows that require both `XQUIK_API_KEY` and `HERMES_TWEET_ENABLE_ACTIONS=true`.

If a requested workflow does not need account-changing behavior, keep it inside `tweet_explore` or `tweet_read`.

## Output Expectations

For research and monitoring, return:
- Short summary.
- Source links or tweet identifiers where available.
- Key accounts, themes, or trends.
- Confidence notes when the data is incomplete.
- Suggested follow-up prompts or monitoring queries.

For action workflows, return:
- The exact action performed.
- The target account or tweet.
- The content used.
- Any returned identifiers or status.
- A reminder to disable actions after the workflow if no longer needed.

## Troubleshooting

If Hermes Agent cannot find the plugin:
- Re-run the install command.
- Check `hermes plugins list`.
- Confirm the active Hermes Agent config is the one the user is running.

If read tools are unavailable:
- Confirm `XQUIK_API_KEY` is configured in the Hermes Agent runtime.
- Restart Hermes Agent after changing environment variables.

If action tools are unavailable:
- Confirm the user explicitly asked for action mode.
- Confirm `HERMES_TWEET_ENABLE_ACTIONS=true` is set.
- Restart Hermes Agent after changing the environment.

If any secret appears in chat or logs:
- Stop the workflow.
- Tell the user to rotate the exposed key.
- Move the replacement value into a local environment or approved secret store.

## References

- Hermes Tweet: https://github.com/Xquik-dev/hermes-tweet
- Hermes Agent Plugins: https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins/
- Build a Hermes Plugin: https://hermes-agent.nousresearch.com/docs/guides/build-a-hermes-plugin/
- Xquik x-twitter-scraper: https://github.com/Xquik-dev/x-twitter-scraper
- Xquik: https://xquik.com
