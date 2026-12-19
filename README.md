# Wally

<div align="center">
### Money, your way.

A username-first financial technology prototype for Nigeria.

[Live prototype](https://wally-prototype.vercel.app/)

![Status](https://img.shields.io/badge/status-interactive%20prototype-black)
![Deployment](https://img.shields.io/badge/deployment-Vercel-black)
![Platform](https://img.shields.io/badge/platform-web-black)

</div>

---

## Overview

Wally explores a simpler way to move and manage money: a memorable username instead of a long account number. The prototype brings wallet management, peer-to-peer transfers, bill payments and digital asset experiences into a single interface.

The product is designed around a clear principle: make everyday financial actions feel intuitive, transparent and accessible.

**Wally is currently an interactive frontend prototype, not a licensed financial service.** All balances, transactions, exchange rates, verification flows and financial instruments are simulated. No real funds are transferred.

## Live experience

**[Launch Wally â](https://wally-prototype.vercel.app/)**

Explore the landing page, create a demo profile and navigate the dashboard. The prototype stores demo state in your browser. Use the profile's reset option to start again.

## Product experience

### WallyTags

A human-readable `@username` is the central identity in the experience. The demo lets users choose a tag, check availability against a predefined set of names, and select a recipient before reviewing a transfer.

### Wallet and transfers

- View a simulated naira balance and hide or reveal it.
- Add demo funds through simulated funding flows.
- Send to a WallyTag, review the recipient and amount, and confirm with a demo PIN.
- Explore simulated bank withdrawal and money-request flows.
- Review transaction details, references and status timelines.

### Bill payments

Explore payment journeys for airtime, mobile data, electricity and cable television. Select a provider, enter the relevant identifier and review the simulated payment before confirmation.

### Digital assets

- View simulated BTC, ETH, USDT, USDC and SOL balances.
- Explore naira-to-crypto and crypto-to-naira swap quotes.
- Review illustrative rates, spread and fees before confirmation.
- Explore simulated deposit networks, wallet addresses and transfer status.

Rates and fees are fixed demo values, not market quotes. Generated addresses and transaction hashes are illustrative and must not be used for real transfers.

### Financial management

- Search and filter transaction activity by type, status and time period.
- View spending and income insights.
- Explore savings vaults and simulated contributions.
- View people, referral rewards and account settings.
- Explore virtual card controls and a simulated checkout.

### Account experience

- Demo registration and login.
- Profile and WallyTag settings.
- Transaction PIN and confirmation screens.
- Simulated identity verification tiers.
- Light and dark themes and notification preferences.

## Design principles

- **Identity first:** make the recipient recognizable before money moves.
- **Clarity over complexity:** keep balances, actions and confirmation details legible.
- **Progressive disclosure:** reveal transaction details at the point they are needed.
- **Responsive by design:** support desktop navigation and mobile-first interaction patterns.
- **Transparent simulation:** clearly distinguish prototype behavior from real financial services.

## Technology

The prototype uses browser-native web technologies:

| Layer | Implementation |
| --- | --- |
| Interface | HTML and CSS |
| Interaction | JavaScript |
| Visual assets | Inline SVG icons and CSS styling |
| State | Browser localStorage |
| Hosting | Vercel |

The current prototype is frontend-only. Demo state is local to each browser; it is not synchronized across devices or users.

## Getting started

### Explore online

Open the [live prototype](https://wally-prototype.vercel.app/) in a modern browser.

### Run locally

Clone or download the repository, then serve the frontend directory with a local static server. For example, if Python is installed:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser. Run the command from the directory containing the frontend entry point. If the repository includes additional build tooling, follow its package configuration instead.

## Demo walkthrough

1. Open the live prototype and select **Get started**.
2. Complete the demo registration and choose a WallyTag.
3. Explore the dashboard and simulated balance.
4. Try sending money to a sample recipient or paying a bill.
5. Review the transaction in Activity.
6. Explore Crypto, Insights, Savings and Profile.

The default transaction PIN is `1234` unless changed in the demo profile. Reset demo data from Profile if you want a clean session.

## Architecture

```text
Browser interface
      â
      âââ Navigation and interaction flows
      âââ Demo transaction and quote logic
      âââ In-browser application state
      âââ localStorage persistence
```

The prototype models financial workflows locally. It does not connect to a banking partner, payment processor, blockchain network or identity verification provider.

## Prototype boundaries

- No real money movement, bank transfers or blockchain transactions.
- No production authentication or identity verification.
- No server-side ledger, custody or cross-user account system.
- Demo credentials and PINs are not suitable for real accounts.
- Some actions, including receipt downloads, exports and support submissions, are simulated interface feedback.
- Clearing browser storage or resetting the demo can remove local state.

Do not enter real banking credentials, identity documents, private keys or other sensitive information.

## Roadmap

Potential next steps, subject to product validation:

- Validate core WallyTag and bill-payment journeys with users.
- Refine accessibility, responsive behavior and error states.
- Separate reusable UI components and application logic.
- Define a production backend, ledger and transaction lifecycle.
- Evaluate regulated payment and identity partners before enabling real transactions.
- Add automated tests, observability and deployment checks.

These are proposed directions, not features currently available in production.

## Feedback

Feedback is welcome on the product experience, visual hierarchy, interaction design, responsiveness and frontend implementation. In particular, consider whether the recipient selection, transaction review and confirmation flows feel clear and trustworthy.

## Project status

**Interactive prototype Â· Live on Vercel**

Built as a product and frontend development project. This repository does not represent a production financial institution or a live financial service.
