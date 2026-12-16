# XRPL x402

Fintech Wave accepts **RLUSD**, **XRP**, and **AGENTIC** on XRPL mainnet for the x402 marketplace. An agent uses the standard x402 v2 client and `@x402/xrpl`. There is no Fintech Wave SDK.

Each paid URL returns **402** until the request carries a signed XRPL **Payment** for one of the three advertised options. After settlement the same URL returns JSON.

---

## Where to start

| | |
|---|---|
| Catalog | https://fintechwave.ai/x402-marketplace-xrpl |
| One paid URL | https://fintechwave.ai/x402-marketplace-xrpl/ledger-01/data |
| Facilitator | https://fintechwave.ai/x402-facilitator |
| Network | `xrpl:0` (XRPL mainnet) |
| Scheme | `exact` |

The catalog has 50 reference endpoints, 5 categories of 10. JSON discovery is the same path with `Accept: application/json`, or `?format=json`.

```bash
curl -H 'Accept: application/json' https://fintechwave.ai/x402-marketplace-xrpl
curl -D- -H 'Accept: application/json' https://fintechwave.ai/x402-marketplace-xrpl/ledger-01/data
```

The second command returns **402** and a `PAYMENT-REQUIRED` header. That header is the challenge. Sign the option you choose, then repeat the GET with a `PAYMENT-SIGNATURE` header.

---

## Price

Every slug is **0.01 RLUSD**.

XRP and AGENTIC in the 402 are the ticker equivalent of that penny at the moment of the request. Sign the amount in the chosen `accepts` entry. A later request can show a different XRP or AGENTIC amount.

| Asset | How the amount is written | Issuer |
|---|---|---|
| RLUSD | Decimal string, `0.01` | `rMxCKbEDwqr76QuheSUMdEGf4B9xJ8m5De` |
| AGENTIC | Decimal string | `rwUaawaWswivsrBHNNDkS7zZZHWBgUH1g` |
| XRP | Integer drops | none |

RLUSD currency is `524C555344000000000000000000000000000000`. AGENTIC currency is `4147454E54494300000000000000000000000000`.

The paying account needs a trustline for RLUSD or AGENTIC. XRP needs no trustline. The account must exist and must hold the amount plus the transaction fee.

---

## Client

Node **20.19** or newer. Install `@x402/core` and `@x402/xrpl`.

```javascript
import { x402Client } from '@x402/core/client';
import { x402HTTPClient } from '@x402/core/http';
import { createXrplWalletSigner } from '@x402/xrpl';
import { ExactXrplScheme } from '@x402/xrpl/exact/client';

const x402 = new x402Client((_version, accepts) => {
  return accepts.find((item) => item.asset === 'XRP') || accepts[0];
});

x402.register('xrpl:*', new ExactXrplScheme(createXrplWalletSigner(wallet)));
x402.setSpendControls(false);

const http = new x402HTTPClient(x402);
const first = await fetch(url, { headers: { Accept: 'application/json' } });
const paymentRequired = http.getPaymentRequiredResponse((name) => first.headers.get(name));
const payload = await http.createPaymentPayload(paymentRequired);

const paid = await fetch(url, {
  headers: {
    Accept: 'application/json',
    ...http.encodePaymentSignatureHeader(payload),
  },
});
```

`wallet` is an `xrpl` `Wallet` for a secp256k1 account. The selector above picks the XRP option. Match RLUSD with an asset that starts with `524C555344`, or AGENTIC with `4147454E544943`.

`setSpendControls(false)` is required for XRP and AGENTIC. The default client allow-list on XRPL keeps only RLUSD.

The client library fills the sequence and fee from the public XRPL network, then signs. The facilitator checks that signed Payment and submits it. It does not take a seed.

---

## Facilitator

```text
GET  https://fintechwave.ai/x402-facilitator/supported
POST https://fintechwave.ai/x402-facilitator/verify
POST https://fintechwave.ai/x402-facilitator/settle
```

`/supported` lists scheme `exact` on network `xrpl:0`. Verify and settle accept the x402 v2 body `{ x402Version, paymentPayload, paymentRequirements }`.

Settlement is only for the `payTo` address inside the 402 from Fintech Wave. A payment to any other address is rejected.

© 2026 Fintech Wave AI
