# Ranktide for AI agents

Connect your agent to Ranktide to research keywords, audit sites, and work with your saved SEO data. This repository contains the Ranktide plugin, its skills, and the connection to the hosted Ranktide MCP server.

## What you can do

- Find and evaluate keywords
- Research competitors and content gaps
- Audit a website and prioritize fixes
- Analyze backlinks and find link prospects
- Track organic and Google Maps rankings
- Work with Google Search Console and Analytics data
- Research AI prompts and track brand mentions, citations, and competitors

## Connect

In Claude Code, run:

```text
/plugin install ranktide --marketplace chrisedington/ranktide-plugin
```

In Codex, add this marketplace, then select **Ranktide** under **Plugins**:

```sh
codex plugin marketplace add chrisedington/ranktide-plugin
```

For Cursor, ChatGPT, and other clients, see the [agent setup guide](https://ranktide.io/docs/agent-setup).

The first time your agent uses Ranktide, sign in and choose your workspace. To check the connection without using credits, ask "Use Ranktide to check my connection and list my projects."

## Plans

You need a Ranktide account. Ranktide is priced by usage credits: research, rank checks and audits spend credits, and reading your saved projects is free. The Free plan includes 1,000 credits to try it. Paid plans start at $19 a month for 10,000 credits, and higher plans add more credits, projects, tracked keywords and team seats. See [ranktide.io/pricing](https://ranktide.io/pricing).

## Try it

- "Research keywords for my website and shortlist the best opportunities."
- "Audit my website and tell me what to fix first."
- "What does competitor.com rank for that I don't?"
- "Which pages are close to ranking in Google Search Console?"
- "Track my rankings for these keywords and summarize what changed."
- "Help me choose prompts to track in AI answers, and show the cost first."

## Included skills

- AI prompt research
- AI visibility audit
- Apply fixes
- Competitive landscape
- Competitor analysis
- Keyword clustering
- Keyword research
- Link prospecting
- Local SEO
- SEO audit
- SEO coach
- SEO project setup
- SEO report

## Data and connected services

The plugin connects to Ranktide. Skills can use your client’s web search or browser to read public pages for evidence, including in Link Prospecting and SEO Audit. Ranktide uses DataForSEO for live search data and reads Google reports from the properties you connect. Fixes can optionally send deployed URLs to IndexNow. The [privacy policy](https://ranktide.io/privacy) covers the providers and how Ranktide stores workspace data.

## Links

- [Ranktide](https://ranktide.io)
- [Documentation](https://ranktide.io/docs)
- [MCP documentation](https://ranktide.io/docs/mcp)
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.ranktide%2Fseo/versions/latest)
- [Privacy policy](https://ranktide.io/privacy)
- [Terms](https://ranktide.io/terms)
- [Support](https://ranktide.io/support)
