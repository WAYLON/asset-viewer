# AssetViewer

> Multi-chain asset aggregation service — unified balance, token metadata, and USD valuation across EVM networks.

AssetViewer is the portfolio layer of a self-hosted Web3 data stack. Given a set of wallet addresses, it aggregates native balances and ERC-20 holdings across multiple chains, enriches them with token metadata, and produces USD-denominated valuations via [`TokenOracle`](../token-oracle).

---

## What It Does

```
Input:  wallet address(es) + chain list
Output: unified asset portfolio with USD values

┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│  Address Set │────►│   AssetViewer   │────►│  Portfolio   │
└──────────────┘     └─────────────────┘     │  Response    │
                            │                │              │
                     ┌──────┴──────┐         │ ETH  $1,240  │
                     │             │         │ USDC $500    │
                  On-chain      TokenOracle  │ HLO  $88     │
                  RPC calls     (prices)     └──────────────┘
```

---

## Features

- **Multi-chain balance fetch** — native + ERC-20 across N EVM chains in parallel
- **Token metadata** — symbol, decimals, logo URI sourced from on-chain + curated lists
- **USD valuation** — integrated with TokenOracle for real-time price feeds
- **Address discovery** — scan known contract interactions to surface non-zero holdings
- **Caching layer** — Redis-backed balance cache with configurable TTL per asset class

---

## Tech Stack

Go / gRPC / gRPC-Gateway / MySQL / Redis / go-ethereum / Docker / sqlc

---

## Project Status

Production — running as part of a multi-chain asset management backend, serving internal dashboards and integrated with external client projects.

---

## Related

- [`chain-collect`](../chain-collect) — on-chain event listener that feeds balance update events
- [`token-oracle`](../token-oracle) — price and metadata service
