# Forexizer Journal

One place for the work around your trades: plan the day, log every trade, review the week. Formerly Forexizer Command Center.

> Live since November 26, 2026. This repository is a public product and engineering case study. The production source code is private.

<p align="center">
  <a href="https://forexizer.app">
    <img src="https://forexizer.app/img/app/dashboard-dark.webp" alt="Forexizer Journal dashboard" width="960">
  </a>
</p>

_Screenshot uses illustrative demo data._

## The problem

Active traders keep plans, account data, prop-firm rules, notes, screenshots, and performance analysis in spreadsheets and tools that don't talk to each other. The context behind each decision gets lost, and it is hard to stay consistent.

Forexizer Journal keeps the whole trading workflow in one workspace, with every stat, note, and calendar entry linked to the trades behind it.

## Product areas

- **Live sync:** read-only connections to MetaTrader 4, MetaTrader 5, and cTrader. Deposits and withdrawals stay out of P&L.
- **Imports:** files from more than 20 brokers and platforms, or any CSV with column mapping. A second file can enrich existing trades with notes and stops.
- **Dashboard:** built from templates and a widget library, with drag-and-drop layout and seven themes.
- **Plan:** bias, watchlist, key levels, daily goals, and reminders before high-impact news.
- **Log and trade detail:** R, P&L, mistakes, emotion, star grades, and the trade's chart next to its notes.
- **Charts:** a candlestick chart with TradingView-style drawing tools, an object tree, box selection, templates, right-click menus, and trade replay that keeps its place across timeframes.
- **Daily logs:** timestamped notes, including voice dictation, linked to the trades taken around them.
- **Review:** custom, scheduled review routines that can be resumed later.
- **Prop firm tracking:** firm presets with phase rules, profit target, daily loss, and drawdown on the dashboard, in reports, and in PDF exports.
- **Backtesting:** bar-by-bar replay of forex, metals, and crypto back to 2020, kept separate from live accounts.
- **Rex AI:** an assistant that answers from the trader's own trades and journal. It does not give signals.
- **AI app connector:** an MCP server with OAuth, so Claude, ChatGPT, and other AI apps can read the journal and stats without write access.
- **Journal, calendar, habits, reports, and coaching:** rich-text notes with folders, PDF reports, and a coach view of a student's trades.

## What I built

I designed the product and wrote the full-stack implementation, mostly working with AI coding agents:

- Multi-account trading data model, analytics, and multi-currency reporting from daily exchange-rate snapshots
- MT4 and MT5 sync workers: Dockerized MetaTrader terminals under Wine on Hetzner VPSs. They claim jobs from the app, log in with read-only investor passwords, and post deal history back. A Cloudflare Durable Object wakes them over WebSocket, and Better Stack heartbeats monitor them.
- cTrader sync through its official API, and a parser for each import format
- A candle store and a fork of KLineChart Pro with drawing tools, an object tree, and trade replay
- An AI assistant with model fallback, and an MCP server with an OAuth provider
- Subscriptions with trials, plan changes, discount codes, and referrals
- An admin console for users, billing, imports, sync, AI, and system health
- A migration from Vercel and Supabase to Cloudflare Workers and PlanetScale

## Engineering

| Area | Technology |
| --- | --- |
| Application | Next.js 15, React 19, TypeScript |
| Hosting | Cloudflare Workers (OpenNext), Durable Objects, R2 |
| Sync workers | Hetzner VPS, Docker, Wine, Python, MetaTrader 4 and 5 |
| Data | PlanetScale Postgres, Prisma |
| Auth | Better Auth, MFA, OAuth provider for MCP |
| AI | Gemini on Vertex AI, Model Context Protocol |
| Client data | TanStack Query |
| UI and charts | Tailwind CSS, Radix UI, Recharts, KLineChart Pro (forked) |
| Editor and reports | Tiptap, React PDF |
| Billing and email | Paddle, Resend |
| Quality | Vitest, Playwright, pytest, Sentry, Better Stack, GitHub Actions |

Some numbers from the private repository: about 1,500 commits, 350+ merged pull requests, 200+ test files, and 65 schema migrations. Every change goes through a PR on a development branch, and CI checks each migration.

## Links

[Visit Forexizer](https://forexizer.app) · [Pricing](https://forexizer.app/pricing) · [Launch post](https://forexizer.app/blog/forexizer-is-live) · [What shipped in the first week](https://forexizer.app/blog/six-days-in)

## Repository scope

This repository contains public documentation only. Private source, infrastructure details, credentials, customer information, and proprietary product logic are left out on purpose.
