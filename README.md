# BlackEarth

**Influencer Collaboration & Affiliate Marketplace**

India-first marketplace prototype inspired by the general workflow of influencer affiliate platforms.

## Development principles
- Build and test with free tools and free tiers first.
- Do not purchase subscriptions or deploy until the prototype is ready and the owner approves.
- Use synthetic demo data and simulated transactions only.
- Never commit passwords, API keys, payment secrets, or personal information.

## Planned workspaces
- **Brands:** products, campaigns, creator applications, tracked sales.
- **Influencers:** campaign discovery, applications, referral links, earnings.
- **Admin:** users, campaigns, transaction review, commission and payout operations.

## Payment models planned
1. Platform checkout — simulation only until a suitable approved marketplace payment provider is selected.
2. Direct brand checkout — tracking prototype only; real order attribution requires verified brand integrations/webhooks.

## Commission lifecycle
Pending → Under validation → Approved → Payable → Paid. Cancelled, refunded, or invalid orders may be rejected or reversed.

## Run locally
Install Node.js, then run:

```bash
npm install
npm run dev
```

## Current status
Initial frontend scaffold. Authentication, database persistence, payment integrations, verified social metrics, brand webhooks, KYC, and production hosting are deferred.

This repository is public. Only commit source code and synthetic demo data.