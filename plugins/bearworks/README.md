# Bearworks for Claude Code

Connects Claude Code to [Bearworks](https://www.bearworks.com), the sales calling platform, through the
Bearworks MCP server at `https://floor.bearworks.com/mcp`.

## What you can do

- Search your org's call history and read transcripts, AI summaries, objections and action items.
- Set dispositions, skip queued calls, and queue new calls for a rep.
- Pull per-rep call, disposition and objection analytics.
- Build, publish and pause AI voice agents, place their phone calls, and read each call's results.

## Setup

1. Install the plugin: `/plugin marketplace add Bear-Works/bearworks-claude-plugin`, then
   `/plugin install bearworks@bearworks`.
2. Run `/mcp`, choose **bearworks**, and sign in with your Bearworks account. Only org owners and admins can
   connect.

## What the plugin runs, sends and fetches

The plugin contains no code. It registers one remote MCP server, `https://floor.bearworks.com/mcp`, which Claude
Code calls over HTTPS with an OAuth token issued by Bearworks when you sign in. Tool calls send their arguments to
Bearworks and return your org's data. Tools that dial phones (`start_dialing`, `place_agent_call`,
`place_agent_call_batch`) or change who answers a number (`assign_phone_number`) act on real phone lines and ask
for `confirm=true`.

## Support

support@bearworks.com · [Privacy policy](https://www.bearworks.com/privacy-policy) ·
[Terms](https://www.bearworks.com/terms) · [API docs](https://floor.bearworks.com/api/v1/external/docs)
