# Solana Token Risk API for bots and AI agents (x402)

Check a Solana token from its mint address. The full report includes a risk verdict with reasons, mint and freeze authorities, holder concentration, liquidity and Token-2022 transfer fees. The API quotes each call in USDC through [x402](https://x402.org) on Solana or Base.

**Base URL:** https://solana-token-check.vercel.app · [Docs](https://solana-token-check.vercel.app/docs/) · [OpenAPI](https://solana-token-check.vercel.app/openapi.json) · [llms.txt](https://solana-token-check.vercel.app/llms.txt)

| Endpoint | What you get | Price |
|---|---|---|
| `GET /v1/report/{mint}` | Full risk report with a verdict, red flags, creator and market data | 0.04 USDC |
| `GET /v1/token/{mint}` | Risk check: mint/freeze authority, top holders, liquidity, pair age, score 0-100 | ~0.001 USDC |
| `GET /v1/price/{mint}` | Price feed: USD price, 5m/1h/6h/24h change, volume & liquidity across all DEX pairs, FDV, market cap | ~0.001 USDC |
| `GET /v1/trending` | Trending Solana tokens with quick risk flags | ~0.002 USDC |
| `GET /v1/new` | Newest Solana tokens with risk flags | ~0.002 USDC |
| `GET /v1/wallet/{address}` | Wallet snapshot: SOL balance, holdings valued in USD | ~0.002 USDC |

## Check a price and request an integration trial

This request reads the price quote without signing a transaction.

```bash
curl -i 'https://solana-token-check.vercel.app/v1/report/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263'
```

Expect HTTP 402 with the price and payment terms in the `PAYMENT-REQUIRED` header. The live quote is the source of truth for the current price.

[Request an integration trial](https://github.com/djubg/solana-data-api-x402/issues/new?title=Integration%20trial). Include what your bot or app needs to check, which language you use, and your approximate request volume. Share public example inputs only.

## Example risk report

This is an excerpt generated from the report code with simulated inputs. It shows the response shape for integration testing.

```json
{
  "verdict": "caution",
  "score": 59,
  "red_flags": [
    "Mint authority active",
    "Low liquidity",
    "No website or social links listed"
  ],
  "token": {
    "transfer_fee": {
      "pct": 1.5
    }
  },
  "holders": {
    "top10_pct": 68
  },
  "liquidity": {
    "total_liquidity_usd": 4200
  }
}
```

## Buy the full risk report with the x402 client

With a funded Solana wallet, the command below signs and submits a real payment for the full risk report (0.04 USDC at the current quote). Use the quote-only request above to check pricing without a wallet.

```bash
npm install
SOLANA_PRIVATE_KEY='YOUR_BASE58_SECRET_KEY' node example.mjs DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263 --report
```

`example.mjs` wraps `fetch` with `@x402/fetch`: the first request gets HTTP 402, the client signs a USDC payment and retries automatically.

Without `--report`, the script calls the separate price feed instead.

Use a dedicated wallet with only a few cents of USDC. Never commit your key.

## From an AI agent (MCP)

Any x402-paying MCP server (for example AgentCash) can call this API: give it the base URL, it discovers the endpoints from `openapi.json` and pays per call.

## Notes

- Data comes from public Solana RPC and DexScreener. Automated data, **not financial advice**.
- Listings for this API are available on [402radar](https://402radar.io/solana-token-check.vercel.app) and [x402 Trust](https://x402-trust.com/provider/solana-token-check.vercel.app).
