# Agent Payment Flow (design draft)

“Book a flight from Dubai to Barcelona.” The agent finds a fare and brings the checkout provider’s payment request to the user’s wallet. Before approving, the traveler can check the itinerary, seller and total. The same flow works for a Japan eSIM or an Amazon gift card.

## Before the wallet opens

![Desktop checkout with a QR code beside flight FL-204 and a mobile travel assistant with an Open in wallet button for the same USD 480 fare.](docs/images/agent-payment-entry.webp)

- **Desktop web.** The checkout page shows the itinerary, seller, order reference and total next to **Scan with your wallet**. The traveler scans the QR code with a compatible wallet on their phone. The code in this mockup is illustrative.
- **Mobile web or app.** The same offer appears in a checkout page or agent chat. Tapping **Open in wallet** follows a deep link on the same device.

The QR code encodes the same merchant-issued payment request as the deep link. Either action opens the wallet at order `FL-204` for USD 480.00. The traveler authorizes payment only after reviewing the order in the wallet.

## Wallet review

![Three concept screens for a Dubai to Barcelona flight: the agent offers a fare, the wallet asks the traveler to approve USD 480, and an expired fare requires a new quote.](docs/images/agent-payment-review.webp)

The middle screen shows a current quote. The right screen shows the alternative if the fare expires while the traveler is reviewing it. All prices and order references below are illustrative.

## What the user reviews

| User request | Purchase details shown before approval | Total |
| --- | --- | --- |
| Book a flight from Dubai to Barcelona | Dubai (DXB) to Barcelona (BCN), 15 January 2030, one way, economy, one adult | USD 480.00 |
| Buy an eSIM for Japan | Japan data plan, 5 GB, valid for 7 days from activation | USD 12.00 |
| Buy an Amazon gift card | Amazon.com (US), USD 50 face value, digital delivery | USD 50.00 |

## Proposed request fields

These are logical fields for a wallet integration. Each checkout provider maps them to its payment link or QR format.

| Field | Example | Use |
| --- | --- | --- |
| `description` | One-way flight from Dubai to Barcelona | Summarize the specific purchase in the approval prompt. |
| `merchant_name` | Example Travel | Identify the seller. Show the checkout provider’s verified origin separately when available. |
| `amount`, `currency` | `480.00`, `USD` | Show the merchant’s quoted order total, including merchant fees, as **Order total**. |
| `payment_amount`, `payment_currency` | `481.25`, `USDC` | Show the amount and asset payable for this order from the final payment instruction. Use these values on the approval button. If the quoted and payable values match, show one total. |
| `asset_id` (for token payments) | Network-qualified contract or issuer and asset code | Resolve the asset from the actual payment instruction using wallet-trusted asset data. Show its symbol in the summary and the full identifier in expandable details. Surface ambiguous or unrecognized assets before approval. |
| `agent_name` (optional display) | Travel Assistant | Show **Requested by Travel Assistant** when the wallet can bind that identity to the request through an authenticated integration. Omit the attribution when an ordinary scan or link provides no authenticated agent identity. |
| `order_ref` (optional) | `FL-204` | Provide a copyable reference for support and receipts. |
| `expires_at` (optional) | `2030-01-10T12:00:00Z` | Carry the quote deadline as an RFC 3339 UTC timestamp. |
| `network` (optional display) | Supplied by the payment method | Show in payment details when relevant to the payer. |

### Example approval when the payment currency differs

| Wallet label | Illustrative value |
| --- | --- |
| Requested by | Travel Assistant (authenticated integration) |
| Merchant | Example Travel |
| Order total | USD 480.00 |
| You pay | 481.25 USDC |
| Approval button | **Pay 481.25 USDC** |

The example assumes a provider quote of 481.25 USDC and no additional wallet fee. If the payer owes a separate fee, show its amount (or estimate) and currency before approval. Keep fees in different assets on separate lines. Show any verified checkout origin separately from the agent and merchant. A signed merchant link establishes its signer’s identity; forwarding it does not identify the agent.

## Payment flow

1. **Get a quote.** The merchant returns a payment request for the selected item. The agent passes the original link or QR payload to the wallet.
2. **Review.** The wallet validates the request according to the payment method, verifies any signature, and shows the seller, purchase details and actual payment amount and currency. The user can decline and return to the agent.
3. **Approve or refresh.** Recheck the deadline when the user taps **Pay**. If the quote has expired, offer to fetch a fresh quote and show its price for a new approval. If the payable amount or asset changes, present the revised terms for approval. Authorize only the terms the user reviewed.
4. **Confirm the result.** The merchant matches the payment result to the order. The agent reports payment and fulfillment separately: for a flight, show “Booking confirmed” once the merchant returns a booking confirmation.

## Design references

| Official reference | What it shows and how it informs this draft |
| --- | --- |
| [Stripe Link agent approval screens](https://link.com/in/agents) | In the USD 180 hotel example, Link shows the requesting agent, merchant name and domain, room, amount and payment method before the traveler chooses **Decline** or **Approve**. Our flight review uses that ordering and labels the final action **Pay USD 480.00**. |
| [Tempo MPP payment page](https://mpp.dev/api/payment-link/photo) · [Official demo guide](https://mpp.dev/guides/payment-links#demo) | The page offers a photo for USD 0.01 and provides a **Continue with Tempo** button. This is the reference for the step between seeing an offer and opening the wallet. The desktop QR and mobile deep link above illustrate how that handoff could work for the flight. |
| [Tempo MPP charge expiry](https://mpp.dev/payment-methods/tempo/charge#with-expiry) | The official example sets a deadline with `expires`. A countdown, disabling payment at expiry and offering **Request a new fare** are proposed wallet UI behaviors. |
