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

See [Agent Payment Flow](AgentPaymentFlow.md) for the proposed fields, purchase examples, approval flow and design references.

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
