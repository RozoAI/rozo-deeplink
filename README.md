# Rozo Deeplink

A universal deeplink and QR code parser for web3 applications.

This monorepo contains the core logic for parsing deeplinks, a React component for scanning QR codes, and a demo application to showcase the functionality.

More info can refer to [QRSpec.md](https://github.com/RozoAI/rozo-deeplink/blob/master/QRSpec.md)

## Packages

- **[@rozoai/deeplink-core](./packages/core)**: The core library for parsing deeplinks from various blockchain and payment protocols. It supports Ethereum (EIP-681), Solana (Solana Pay), Stellar (SEP-7), and more.

- **[@rozoai/deeplink-react](./packages/scan-qr)**: A React component for scanning QR codes on the web. It uses `@rozoai/deeplink-core` to parse the scanned data and provides a simple interface for developers to integrate QR code scanning into their web applications.

- **[@rozoai/deeplink-react-native](./packages/react-native)**: A React Native component for scanning QR codes in Expo and Bare React Native apps. It uses `expo-barcode-scanner` and `@rozoai/deeplink-core` to provide seamless QR code scanning for mobile applications.

## Agent payment requests (design draft)

“Book a flight from Dubai to Barcelona.” The agent finds a fare and brings the checkout provider’s payment request to the user’s wallet. Before approving, the traveler can check the itinerary, seller and total. The same flow works for a Japan eSIM or an Amazon gift card.

![Three concept screens for a Dubai to Barcelona flight: the agent offers a fare, the wallet asks the traveler to approve USD 480, and an expired fare requires a new quote.](docs/images/agent-payment-review.webp)

The middle screen shows a current quote. The right screen shows the alternative if the fare expires while the traveler is reviewing it. All prices and order references below are illustrative.

### What the user reviews

| User request | Purchase details shown before approval | Total |
| --- | --- | --- |
| Book a flight from Dubai to Barcelona | Dubai (DXB) to Barcelona (BCN), 15 January 2030, one way, economy, one adult | USD 480.00 |
| Buy an eSIM for Japan | Japan data plan, 5 GB, valid for 7 days from activation | USD 12.00 |
| Buy an Amazon gift card | Amazon.com (US), USD 50 face value, digital delivery | USD 50.00 |

### Proposed request fields

These are logical fields for a wallet integration. Each checkout provider maps them to its payment link or QR format.

| Field | Example | Use |
| --- | --- | --- |
| `description` | One-way flight from Dubai to Barcelona | Summarize the specific purchase in the approval prompt. |
| `merchant_name` | Example Travel | Identify the seller. Show the checkout provider’s verified origin separately when available. |
| `amount`, `currency` | `480.00`, `USD` | Show the total including applicable fees and repeat it on the approval button. |
| `order_ref` (optional) | `FL-204` | Provide a copyable reference for support and receipts. |
| `expires_at` (optional) | `2030-01-10T12:00:00Z` | Carry the quote deadline as an RFC 3339 UTC timestamp. |
| `network` (optional display) | Supplied by the payment method | Show in payment details when relevant to the payer. |

### Payment flow

1. **Get a quote.** The merchant returns a payment request for the selected item. The agent passes the original link or QR payload to the wallet.
2. **Review.** The wallet validates the request according to the payment method, verifies any signature, and shows the seller, purchase details, total and currency. The user can decline and return to the agent.
3. **Approve or refresh.** Recheck the deadline when the user taps **Pay**. If the quote has expired, offer to fetch a fresh quote and show its price for a new approval. Otherwise, authorize the displayed purchase.
4. **Confirm the result.** The merchant matches the payment result to the order. The agent reports payment and fulfillment separately: for a flight, show “Booking confirmed” once the merchant returns a booking confirmation.

**Design references.** Link shows how to review an agent’s purchase request. Tempo demonstrates a checkout handoff and supports quote expiry. The screens above illustrate this proposal. [Link approval screens](https://link.com/in/agents) · [Tempo checkout demo](https://mpp.dev/api/payment-link/photo) · [Charge expiry example](https://mpp.dev/payment-methods/tempo/charge#with-expiry)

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
