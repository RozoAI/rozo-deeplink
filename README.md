# Rozo Deeplink

A universal deeplink and QR code parser for web3 applications.

This monorepo contains the core logic for parsing deeplinks, a React component for scanning QR codes, and a demo application to showcase the functionality.

More info can refer to [QRSpec.md](https://github.com/RozoAI/rozo-deeplink/blob/master/QRSpec.md)

## Packages

- **[@rozoai/deeplink-core](./packages/core)**: The core library for parsing deeplinks from various blockchain and payment protocols. It supports Ethereum (EIP-681), Solana (Solana Pay), Stellar (SEP-7), and more.

- **[@rozoai/deeplink-react](./packages/scan-qr)**: A React component for scanning QR codes on the web. It uses `@rozoai/deeplink-core` to parse the scanned data and provides a simple interface for developers to integrate QR code scanning into their web applications.

- **[@rozoai/deeplink-react-native](./packages/react-native)**: A React Native component for scanning QR codes in Expo and Bare React Native apps. It uses `expo-barcode-scanner` and `@rozoai/deeplink-core` to provide seamless QR code scanning for mobile applications.

## Agent payment requests on Stellar (design draft)

An agent can hand a merchant’s payment link to the user for approval in their own wallet. In this example, the user wants 10 USDC of OpenRouter credit. The agent opens the checkout provider’s signed `web+stellar:pay` URI or shows the same URI as a QR code. Only the wallet asks the user to sign.

![Concept showing an agent requesting an OpenRouter top-up, a wallet reviewing the 10 USDC payment, and the alternative review screen after the quote expires.](docs/images/agent-payment-review.webp)

*Illustrative wallet screens for the [Freighter Mobile design discussion](https://github.com/stellar/freighter-mobile/issues/709). The third screen shows what happens if the quote expires before signing.*

### Request fields

Use [SEP-7 pay](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0007.md) for the destination, amount, asset, memo and memo type. Put the human-readable purpose in `msg`. The checkout provider signs the complete URI, including any optional metadata, using SEP-7’s `origin_domain` and `signature` mechanism. The following query parameters are proposed extensions for classic Stellar payments.

| Proposed parameter | Example (decoded) | Wallet behavior |
| --- | --- | --- |
| `merchant_name` | `OpenRouter` | Show the service name supplied by the request signer alongside the verified signing domain. |
| `order_ref` | `DEMO-42` | Show a copyable merchant reference. Keep the on-chain memo and its type exactly as supplied. |
| `expires_at` | `2030-01-15T12:00:00Z` | Interpret as an absolute RFC 3339 UTC deadline. At or after the deadline, require a fresh quote. |

Each extension is optional and may appear once. Encode values as UTF-8 percent-encoded query parameters. The current [Stellar parser](packages/core/src/protocols/stellar.ts) returns extension values in `extra_params` and the original URI in `raw.data`. Signature verification, expiry enforcement and review screens are proposed wallet responsibilities.

### Payment flow

1. **Request.** The checkout provider creates the quote. The agent forwards the original URI unchanged so the wallet can verify the signature.
2. **Review.** The wallet validates the signed URI and network, then shows the verified source domain, purchase purpose and exact payment amount. Make the recipient, asset issuer, fee and memo available before approval. A fixed quote locks its amount. An ordinary SEP-7 request with no amount lets the user enter one. An unsigned request has an unverified source and uses the wallet’s ordinary review flow.
3. **Approve or refresh.** Check the deadline again when the user taps **Pay**. For an expired quote, return the user to the initiating checkout to request a new one. Reject an invalid signature, duplicate parameters or a malformed deadline before signing. If the user declines, end the request.
4. **Settle.** After approval, submit the signed payment through the agreed SEP-7 flow. The merchant checks the ledger result against its order, including asset, destination, amount, memo and quote policy, before confirming credit to the agent. Older wallets may ignore extension fields, so the merchant also handles late payments.

**Design references.** Link illustrates how an agent presents the merchant, item and amount for approval. Tempo illustrates a browser-to-wallet payment handoff and a deadline on a charge. The expiry screen above is a proposed Freighter interaction. [Link approval screens](https://link.com/in/agents) · [Tempo payment page demo](https://mpp.dev/api/payment-link/photo) · [Tempo charge expiry example](https://mpp.dev/payment-methods/tempo/charge#with-expiry)

## Demo

- **[Demo Application](./apps/demo)**: A Next.js application that demonstrates how to use `@rozoai/deeplink-core` and `@rozoai/deeplink-react`. It includes a simple UI for parsing deeplinks from a text input and a QR code scanner.
- **Some Screenshots**
  
|  |  | |
|--|--|--|
|  <img width="1276" height="1888" alt="image" src="https://github.com/user-attachments/assets/10e5fbb2-372a-45c9-aa26-08997aac2662" /> |   <img width="1276" height="1888" alt="image" src="https://github.com/user-attachments/assets/f66641b0-28f9-4643-876c-d094c5f607ce" /> |  <img width="1174" height="1888" alt="image" src="https://github.com/user-attachments/assets/5951bc5d-6a7d-479e-b16a-d4c947dbe65f" />|










## Getting Started

To get started with the demo application, follow these steps:

1. **Install dependencies:**
   ```bash
   pnpm install
   ```

2. **Build the packages:**
   ```bash
   pnpm build
   ```

3. **Run the development server:**
   ```bash
   pnpm --filter demo dev
   ```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request if you have any suggestions or improvements. 

## Secret scanning

Enable the local gitleaks pre-commit hook once per clone: `brew install gitleaks pre-commit && pre-commit install` (config in `.pre-commit-config.yaml`). CI also runs a report-only scan in `.github/workflows/secret-scan.yml`.
