# Crypnoos Architecture Overview

This is a high-level, public overview. Implementation details, internal endpoints, operational tooling and infrastructure configuration are private.

```text
┌─────────────────────────────────────────────────────────────┐
│                        Web client                           │
│  React + TypeScript + Vite + Tailwind CSS                  │
│  Routing, state, UI, documentation, wallet screens          │
└───────────────┬───────────────────────────────┬─────────────┘
                │                               │
                │ read/write API requests       │ local wallet vault
                ▼                               ▼
┌──────────────────────────────┐      ┌────────────────────────┐
│        Service layer         │      │   Device storage       │
│  Social graph, events,       │      │  Encrypted wallet      │
│  market aggregation, AI,     │      │  metadata and vault    │
│  documentation data          │      │  (browser local store) │
└───────────────┬──────────────┘      └───────────┬────────────┘
                │                                 │
                ▼                                 ▼
┌──────────────────────────────┐      ┌────────────────────────┐
│   Public data adapters       │      │   Public blockchain    │
│  Market data, public chain   │      │   reads and explorer   │
│  reads, AI provider gateway  │      │   links                │
└──────────────────────────────┘      └────────────────────────┘
```

## Main product layers

### Web client

- React and TypeScript application built with Vite.
- TanStack Query manages asynchronous product data.
- A responsive interface supports desktop, tablet and mobile layouts.
- Documentation is available inside the same application shell.

### Service layer

- Handles social graph features, profiles, events, campaigns and product configuration.
- Aggregates public market and chain data for read-only product views.
- Serves the Crypnoos AI route with server-side validation and usage controls.
- Keeps provider credentials and operational configuration outside the browser and outside this repository.

### Self-custody wallet

- Wallet creation, import, unlock and signing flows are designed around client-side key handling.
- Recovery phrases and private keys are never sent to Crypnoos servers.
- The wallet is separate from the Crypnoos account: signing in or out of the social account does not delete or merge wallet data.
- Network and address validation is applied before any signing action is offered.
- On-chain actions require explicit user confirmation and clear network context.

### Data and integrations

- Market information is served through application-side aggregation and caching, with source status shown to the user.
- Blockchain data is read from public network interfaces and explorer/indexing services where available.
- AI generation uses a server-side provider gateway; the browser never receives provider credentials.
- When a data source is missing or delayed, the interface shows an unavailable or stale state rather than inventing a value.

### Documentation and brand assets

- Product documentation is maintained as structured content inside the application.
- Official logos, icons and mascot assets are distributed with the product.
- Public brand assets are collected in this repository's `brand/` directory for showcase purposes.

## Design principles

1. **Honest states** — unavailable data is labeled unavailable; preview and demo states are disclosed.
2. **User-controlled wallet** — wallet secrets stay on the user's device.
3. **Explicit network context** — chain and asset context is shown before signing or payment actions.
4. **Clear boundaries** — social accounts and self-custody wallets are independent.
5. **Readable product surface** — dense crypto information is organized into focused workspaces and cards.
