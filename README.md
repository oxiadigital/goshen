<div align="center">
  <img src="assets/banner-goshen.svg" alt="Goshen â€” trading workspace, execution engine, broker bridge" width="100%" />
</div>

<h1 align="center">Goshen</h1>

<p align="center">
  <strong>A complete trading ecosystem â€” real-time workspace, server-side execution engine, multi-broker bridge, and signal-bot tooling.</strong><br />
  One account. One session. Market data, orders and settlement wired end-to-end.
</p>

<p align="center">
  <img alt="Goshen Platform: private" src="https://img.shields.io/badge/Goshen%20Platform-private-7B61FF?style=flat-square" />
  <img alt="Goshen Signal Bot: public" src="https://img.shields.io/badge/Goshen%20Signal%20Bot-public-00A79E?style=flat-square" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Node.js 22+" src="https://img.shields.io/badge/Node.js-22%2B-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img alt="Chrome MV3" src="https://img.shields.io/badge/Chrome-MV3-4285F4?style=flat-square&logo=googlechrome&logoColor=white" />
</p>

---

## The Goshen ecosystem

Goshen is a trading platform built as a set of cooperating products: a pixel-accurate web workspace and admin tower, a NestJS + PostgreSQL platform API, a standalone execution engine that talks to brokers, and a Manifest V3 extension that hands the engine a broker session once so trading can continue **server-side** with the browser closed.

The signal-bot monorepo is the public side of the ecosystem: a React Native app, a Node/Express backend, and a Chrome extension that surface Goshen signals and automation.

## Repositories

| Repository | Visibility | What it is |
| :--- | :---: | :--- |
| **[`goshen-platform`](https://github.com/oxiadigital/goshen-platform)** | ðŸ”’ **Private** | The full trading platform: Next.js workspace, admin control tower, NestJS + Prisma API, execution engine, and the **Goshen Connect** extension. Access is limited to the Goshen team and approved collaborators. |
| **[`goshen-signal-bot`](https://github.com/oxiadigital/goshen-signal-bot)** | ðŸŒ **Public** | Monorepo for the Goshen Signal Bot: React Native + Expo app, Node.js + Express backend, and the MV3 signal extension. |
| **[`goshen-signal-bot-app`](https://github.com/oxiadigital/goshen-signal-bot-app)** | ðŸŒ **Public** | Android build pipeline for the Signal Bot app (GitHub Actions â†’ APK). |

> **Private repository:** `goshen-platform` is not publicly browsable. If you are a collaborator, use your existing access. Otherwise open an issue in this repository with your GitHub username and the reason for access.

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    W["Goshen Web<br/>workspace + chart"]
    A["Admin Tower"]
    M["Signal Bot<br/>mobile app"]
    X["Goshen Connect<br/>Chrome MV3"]
  end

  subgraph Platform
    API["Platform API<br/>NestJS + Prisma"]
    ENG["Execution Engine<br/>REST + WebSocket"]
    PG[("PostgreSQL")]
  end

  subgraph Brokers
    PO["Pocket Option"]
    QX["Quotex"]
    IQ["IQ Option"]
    OT["Olymp Trade"]
    BN["Binomo"]
    DV["Deriv"]
  end

  W --> API
  W --> ENG
  A --> API
  M --> API
  X --> ENG
  API --> PG
  ENG --> PG
  ENG --> PO & QX & IQ & OT & BN & DV
```

## What the platform includes

- **Trading workspace** â€” live charts, indicators, signal panel, one-click and timed orders, open-trade markers, settlement effects, and Demo/Live balance switching.
- **Server-side execution** â€” a persistent engine socket per user, broker and balance. Orders and settlements come from the broker's own events; the browser is only needed once to capture the session.
- **Multi-broker bridge** â€” Pocket Option, Quotex, IQ Option, Olymp Trade, Binomo and Deriv adapters behind one session manager.
- **Goshen Connect (MV3)** â€” extension-first broker linking, session handoff, cookie fallback, and an animated gateway â†’ relay â†’ auth â†’ verify timeline.
- **Copy trading** â€” trader search, private profiles, follower ledgers, and broker-level execution.
- **Wallet, affiliates and rewards** â€” deposits, withdrawals, payout reviews, affiliate trees and reward campaigns.
- **Admin control tower** â€” users, KYC, wallets, treasury, payouts, governance, audit trail and system health.
- **Security** â€” AES-256-GCM encrypted broker sessions at rest, server-side secrets only, and no broker credentials in client code.

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Web & admin | Next.js 15, React 19, TypeScript, custom canvas chart engine |
| Platform API | NestJS, Prisma, PostgreSQL, JWT + TOTP |
| Execution engine | Node.js 22+, Express, `ws`, native TypeScript |
| Extension | Chrome Manifest V3, service worker, MAIN-world hook |
| Monorepo | pnpm workspaces, TypeScript project references |

## Getting started

### Public signal-bot monorepo

```bash
git clone https://github.com/oxiadigital/goshen-signal-bot.git
cd goshen-signal-bot
pnpm install
```

### Private platform

The platform repository requires access. Once you have it:

```bash
git clone https://github.com/oxiadigital/goshen-platform.git
cd goshen-platform
pnpm install
pnpm db:generate
pnpm dev
```

Full setup, environment variables and database migrations are documented in the platform repository's `README.md`.

## Project status

| Component | Status |
| :--- | :--- |
| Trading workspace & admin tower | Active development |
| Platform API & ledger | Active development |
| Execution engine (server-side orders/settlement) | Pocket Option verified end-to-end; additional broker adapters in progress |
| Goshen Connect extension | `v1.6.1` release â€” Pocket Option, Quotex, IQ Option, Olymp Trade, Binomo, Deriv |
| Signal Bot monorepo | Public |
| Signal Bot Android build | Public |

## Security

- Broker sessions are encrypted at rest with AES-256-GCM and never returned by the API.
- Trading credentials and provider keys live only on the server.
- The extension captures the broker's own session frame once; it does not rewrite or block broker traffic.
- Report a security concern privately to the maintainers instead of opening a public issue.

## Contact

Maintained by **[oxiadigital](https://github.com/oxiadigital)**.

For platform access, partnership or security questions, open an issue in this repository.
