# Payments

KejaApp has exactly one payment integration: **Support KejaApp**, a voluntary M-Pesa service charge a signed-in user can optionally pay directly to the app's developer. It is unrelated to rent, deposits, agency fees, or mover charges - see the [Payment Boundary](https://github.com/Abdurleone/kejaapp/blob/main/README.md#payment-boundary), which this feature does not cross. KejaApp never holds, routes, or takes a cut of money between users.

For the complete code walkthrough (exact request/response shapes, env var setup) see [Payments.md](https://github.com/Abdurleone/kejaapp/blob/main/docs/dev/Payments.md) in the repo. This page is the high-level summary.

## Why STK push, not custody

Safaricom's M-Pesa STK push always credits whoever owns the paybill/till it's run against - there's no way to have a tenant's STK push land directly in an arbitrary third party's account. A genuinely non-custodial "pay my landlord via M-Pesa" feature would need every landlord to register and configure their own Daraja API credentials, real friction most individual landlords wouldn't have. That's exactly why this feature only ever pays the app operator's own shortcode.

## Flow

`POST /api/support-payments` (authenticated) takes a phone number and amount, normalizes the phone to Daraja's required shape, and triggers the STK push via the app's own Daraja credentials. A `SupportPayment` record is created as `pending`; the frontend polls `GET /api/support-payments/:id` while the user completes the M-Pesa PIN prompt on their phone. Safaricom calls back to a webhook (`POST /api/support-payments/callback/:secret`, public since Safaricom's servers carry none of kejaapp's own cookies) with the real result, updating the record to `completed`/`failed`/`cancelled`. The `:secret` path segment must match `MPESA_CALLBACK_SECRET` - Daraja callbacks carry no signature of their own, and the earlier design (relying on `CheckoutRequestID` as an "unguessable" lookup key) turned out to be forgeable by the paying user themselves, since that ID is returned to them directly - see the second security audit entry on [Roadmap](Roadmap) for the full writeup.

Same "empty = disabled" convention as `VAPID_*`/`GOOGLE_CLIENT_ID`: unset `MPESA_*` credentials make the endpoint 503 instead of calling Daraja with nothing. `MPESA_CALLBACK_SECRET` is required with teeth once the other four are set, same as `STORAGE_DRIVER=s3`'s `S3_*` group - a missing value fails loudly at startup.

## Setup

Register at [developer.safaricom.co.ke](https://developer.safaricom.co.ke) for a free sandbox app to build/test against - its Shortcode/Passkey fields commonly show `N/A`, which is expected: those two are fixed constants shared by every sandbox app (`174379` and Safaricom's own published passkey), not per-app values, and sandbox STK pushes only work against Safaricom's test phone `254708374149`. A real paybill/till needs Safaricom's own separate business onboarding before production credentials exist, which also issues app-specific production Shortcode/Passkey values. Generate a random `MPESA_CALLBACK_SECRET` and set it as the callback URL's final path segment - unlike Safaricom's C2B API, STK push has no separate callback registration step; `mpesaService.js` sends the callback URL directly in every STK push request. `render.yaml` already declares `MPESA_CONSUMER_KEY`/`MPESA_CONSUMER_SECRET`/`MPESA_SHORTCODE`/`MPESA_PASSKEY`/`MPESA_CALLBACK_URL`/`MPESA_CALLBACK_SECRET` as Blueprint vars - see [Live](Live) for what's still pending.
