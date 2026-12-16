# GMGN & Dexscreener endpoint reference (Solana)

Unauthenticated surface used for read-only token forensics. All verified working.

## Dexscreener

| Purpose | Endpoint |
|---|---|
| All pairs for a mint | `GET https://api.dexscreener.com/latest/dex/tokens/<mint>` |
| Canonical single pair | `GET https://api.dexscreener.com/latest/dex/pairs/solana/<pairAddress>` |

Returns `{ pairs: [...] }` for a mint. A migrated pump.fun token yields **2+ pairs**
(bonding curve + pumpswap). Pick by non-empty `liquidity.usd`, not array order.

Useful fields per pair:

```
chainId, dexId, pairAddress
baseToken.{address,name,symbol}, quoteToken.{address,symbol}
priceUsd, priceNative
marketCap, fdv
liquidity.{base,quote,usd}          // quote = reserve in quote token (e.g. SOL)
volume.{m5,h1,h6,h24}
txns.{m5,h1,h6,h24}.{buys,sells}
priceChange.{m5,h1,h6,h24}
pairCreatedAt                        // ms epoch
```

`sol_usd = priceUsd / priceNative`.
`quote_reserve_usd = liquidity.quote * sol_usd`.
Price impact of an order ≈ `order_size_usd / quote_reserve_usd`.

## GMGN

Bare `curl` → `403`. Required headers:

```
-A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 Chrome/131.0 Safari/537.36"
-H "Referer: https://gmgn.ai/"
```

| Purpose | Endpoint | Status |
|---|---|---|
| Holder/insider/smart-money aggregates | `GET https://gmgn.ai/api/v1/token_stat/sol/<mint>` | 200 |
| Token metadata + supply + SOL liquidity | `GET https://gmgn.ai/api/v1/token_info/sol/<mint>` | 200 |
| OHLC candles (`/defi/quotation/v1/charts/...`, `/api/v1/chart/...`) | — | 404 |
| `token_top_holders`, `token_holders`, `token_smart_money` | — | 404 |

Wrapped in `{"code":0,"reason":"","message":"success","data":{...}}`.

### `token_stat` field glossary

| Field | Meaning |
|---|---|
| `holder_count` | total holders |
| `bluechip_owner_count` / `_percentage` | holders GMGN classifies as blue-chip wallets — smart money presence |
| `signal_count`, `degen_call_count` | KOL / degen call activity |
| `top_10_holder_rate` | top-10 concentration |
| `top70_sniper_hold_rate` | sniper-held share |
| `bot_degen_count`, `bot_degen_rate` | automated/bot wallets — compare against `holder_count` |
| `fresh_wallet_rate` | brand-new wallet share |
| `creator_hold_rate`, `creator_token_balance`, `creator_created_count` | dev still in? serial launcher? |
| `dev_team_hold_rate` | team holdings |
| `top_bundler_trader_percentage` | bundled-buy share |
| `top_rat_trader_percentage` | round-trip / wash pattern share |
| `top_entrapment_trader_percentage` | wallets that lured others in |
| `private_vault_hold_rate` | locked/private vault share |

### `token_info` fields

`address, symbol, name, decimals, logo, biggest_pool_address, open_timestamp,
holder_count, circulating_supply, total_supply, max_supply, liquidity (in SOL),
creation_timestamp`.

`creation_timestamp` < `open_timestamp` — the gap is the bonding-curve phase.

## Solana public RPC

`POST https://api.mainnet-beta.solana.com`, `Content-Type: application/json`.

- `getTokenSupply` — works, gives total supply + decimals.
- `getTokenLargestAccounts` — frequently `429` under repeated calls; skip rather than loop.
