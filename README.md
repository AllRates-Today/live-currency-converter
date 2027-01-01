# Live Currency Rates — `live-currency-rates`

A zero-dependency TypeScript library that **fetches the rate and does the conversion in one call**: `Convert(100).from('USD').to('EUR')`. It works out of the box with no API key, and you can point it at a different rate provider whenever you need more currencies or real-time data.

Published to npm as **[`live-currency-rates`](https://www.npmjs.com/package/live-currency-rates)**. The repo also ships a static demo page under `docs/`.

[![npm](https://img.shields.io/npm/v/live-currency-rates?color=cb3837)](https://www.npmjs.com/package/live-currency-rates)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/live-currency-rates)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6.svg)](https://www.typescriptlang.org/)
[![Powered by AllRatesToday](https://img.shields.io/badge/Powered%20by-AllRatesToday-orange.svg)](https://allratestoday.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 🚀 Features

- 🔗 **Fluent API** — `Convert(amount).from(x).to(y)`, plus `Rate`, `Rates` and `Symbols`
- 🆓 **No key needed** — defaults to the free Frankfurter (ECB) provider
- 🔀 **Three providers, one interface** — swap the data source without touching call sites
- 📦 **Zero runtime dependencies** — built on the platform `fetch`; ships CJS + ESM + `.d.ts`
- ⏱️ **Built-in timeout** — every request is aborted after 10s by default (`AbortSignal.timeout`)
- 🔠 **Case-insensitive codes** — `from('usd')` and `from('USD')` behave identically

## 📦 Installation

```bash
npm install live-currency-rates
```

Requires a runtime with global `fetch` and `AbortSignal.timeout` (Node 18+, modern browsers, Deno, workers).

## 🏁 Quick start

```typescript
import { Convert } from 'live-currency-rates';

const result = await Convert(100).from('USD').to('EUR');
console.log(result.amount); // converted amount
console.log(result.rate);   // rate used
```

No configuration, no signup — the default provider is Frankfurter (European Central Bank reference rates).

CommonJS works too:

```javascript
const { Convert } = require('live-currency-rates');

Convert(100).from('USD').to('EUR').then(r => console.log(r.amount));
```

## 🔀 Providers

| Provider | Key required | Coverage | Source |
|---|---|---|---|
| `frankfurter` *(default)* | no | ~30 currencies | European Central Bank daily reference rates, via `api.frankfurter.dev` |
| `fawaz` | no | 200+ incl. crypto | `@fawazahmed0/currency-api`, served from the jsDelivr CDN |
| `allrates` | yes | 160+ currencies | AllRatesToday — mid-market rates, no retail spread |

Provider selection is resolved per call: an explicit `provider` wins; otherwise supplying an `apiKey` selects `allrates`; otherwise `frankfurter`.

```typescript
import { setup, Convert } from 'live-currency-rates';

setup({ provider: 'fawaz' });          // free, 200+ currencies incl. crypto
setup({ apiKey: 'art_live_...' });     // implies provider: 'allrates'
```

## 🔑 Get your API key

The `allrates` provider calls `https://allratestoday.com/api/v1/rates` and `/api/v1/symbols` with an `Authorization: Bearer <key>` header. Get a free key at **[allratestoday.com/register](https://allratestoday.com/register)**. Calling it without a key throws before any request is made. The keyed API sends no CORS headers, so in browser code use a keyless provider or call your own backend that holds the key.

## 📚 API reference

| Export | Signature | Returns |
|---|---|---|
| `Convert` | `Convert(amount, config?).from(code).to(code)` | `Promise<ConvertResult>` |
| `Rate` | `Rate(code, config?).to(code)` | `Promise<RateResult>` |
| `Rates` | `Rates(base, targets?, config?)` | `Promise<Record<string, number>>` |
| `Symbols` | `Symbols(config?)` | `Promise<Record<string, string>>` |
| `setup` | `setup(config)` | `void` |

`Convert` is also the default export.

### `Convert`

```typescript
const result = await Convert(250).from('GBP').to('JPY');
// { amount, rate, from: 'GBP', to: 'JPY', originalAmount: 250 }
```

`amount` is computed client-side as `originalAmount * rate`.

### `Rate`

```typescript
const { rate, from, to } = await Rate('USD').to('EUR');
```

### `Rates`

```typescript
const rates = await Rates('USD', ['EUR', 'GBP', 'JPY']);
// { EUR: …, GBP: …, JPY: … }  (with `frankfurter`, also USD: 1)
```

Omit the target list to get every rate the provider publishes for that base. With `frankfurter`, the base currency is always included as `1` (the upstream API omits it), whether or not you pass a target list.

### `Symbols`

```typescript
const symbols = await Symbols();
// { USD: 'United States Dollar', EUR: 'Euro', … }
```

Codes are normalised to uppercase across all three providers.

### `setup`

```typescript
setup({
  provider: 'frankfurter', // | 'fawaz' | 'allrates'
  apiKey: 'art_live_...',  // only used by 'allrates'
  baseUrl: '...',          // override the provider endpoint
  timeout: 10000,          // ms, default 10000
});
```

`setup()` replaces the global config. Every call also accepts the same object as its last argument for a one-off override, which is merged over the global config:

```typescript
await Convert(10, { apiKey: 'art_live_...' }).from('USD').to('EUR');
```

## 💡 Recipes

### React — render a price in the user's currency

```tsx
import { useEffect, useState } from 'react';
import { Convert } from 'live-currency-rates';

function Price({ usd, currency }: { usd: number; currency: string }) {
  const [local, setLocal] = useState<number | null>(null);

  useEffect(() => {
    Convert(usd).from('USD').to(currency).then(r => setLocal(r.amount));
  }, [usd, currency]);

  return <span>{local == null ? '…' : `${local.toFixed(2)} ${currency}`}</span>;
}
```

### Express — a convert endpoint

```javascript
const express = require('express');
const { Convert } = require('live-currency-rates');

const app = express();

// GET /convert?amount=100&from=USD&to=EUR
app.get('/convert', async (req, res) => {
  const { amount, from, to } = req.query;
  const result = await Convert(Number(amount)).from(from).to(to);
  res.json(result);
});

app.listen(3000);
```

### Next.js — a rate in a Route Handler

```typescript
import { Rate } from 'live-currency-rates';

export async function GET() {
  const { rate } = await Rate('USD').to('EUR');
  return Response.json({ usdEur: rate });
}
```

## 🛡️ Error handling

Every failure surfaces as a thrown `Error`:

| Condition | Message |
|---|---|
| Non-2xx HTTP response | The upstream `error` field, else `HTTP <status>` |
| `allrates` used with no key | `API key required for \`allrates\` provider…` |
| Unknown base code (`fawaz`) | `Unknown currency: <CODE>` |
| Target missing from the response | `No rate available for <FROM> -> <TO>` |
| Request exceeds `timeout` | `AbortSignal.timeout` aborts the fetch |

## 🖥️ Demo site

`docs/` contains a dependency-free converter page plus a 40-question FAQ, deployed to GitHub Pages by the `Deploy Pages` workflow (`.github/workflows/pages.yml`) on every push to `main`. The page imports the published package straight from `esm.sh` and converts using the free Frankfurter provider, so it needs no key and no build step.

Live at [allrates-today.github.io/live-currency-converter](https://allrates-today.github.io/live-currency-converter/) — the canonical URL declared in `docs/index.html` and in the `homepage` field of `package.json`.

## 💡 Notes

- **Build:** `npm run build` bundles CJS + ESM + type declarations with `tsup`; only `dist/` is published.
- **Tests:** `npm test` runs Vitest against `src/index.test.ts`. That suite was written against the earlier AllRatesToday-only API — it asserts an `amount` query parameter and a `{ from, to, rate }` response envelope that the current multi-provider `src/index.ts` does not produce — so parts of it fail until it is rewritten. Treat it as known-stale, not as a signal about the library.
- **Rate freshness** depends on the provider: Frankfurter publishes daily ECB reference rates, while the AllRatesToday provider serves real-time mid-market rates.

## 🤖 Use it from an AI agent

The same rates are available to coding agents and LLM tools without a second integration:

- **Claude Code plugin** (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday`
- **Hosted MCP endpoint**: `https://allratestoday.com/api/mcp` — Streamable HTTP, keyless, nothing to install
- **Local MCP servers**: `npx -y @allratestoday/mcp-server` (live mid-market rates) · `npx -y @allratestoday/central-bank-mcp` (official central-bank rates)
- **Trial key for agents, no signup**: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days, enough to try live rates (all history and dated rates, market and official, need the Medium plan or higher); both MCP servers expose it as `request_trial_key`
- **Daily Reference Rate** (first published 2026-10-12): one fixed USD table per business day, the 16:00 London median of minute samples, never revised — keyless at `https://allratestoday.com/api/open/reference-rate`, `get_reference_rate` in the MCP server
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt)

## 🔗 Links

- **npm:** [live-currency-rates](https://www.npmjs.com/package/live-currency-rates)
- **Repository:** [github.com/AllRates-Today/live-currency-converter](https://github.com/AllRates-Today/live-currency-converter)
- **Website:** [allratestoday.com](https://allratestoday.com)
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- **API docs:** [allratestoday.com/docs](https://allratestoday.com/docs)
- **Free API key:** [allratestoday.com/register](https://allratestoday.com/register)
- **Status:** [allratestoday.com/status](https://allratestoday.com/status)
- **Postman:** [allratestoday.com/postman](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- **Support:** [allratestoday.com/contact](https://allratestoday.com/contact)
- **Dashboard:** [allratestoday.com/profile](https://allratestoday.com/profile)

## 📜 License

MIT — see [LICENSE](LICENSE).

<sub>AllRatesToday is a trading name of ALLRATESTODAY LIMITED, registered in England and Wales, company number 17660007.</sub>
