# Payments

JakezApp has exactly one payment integration: **Support JakezApp**, a voluntary M-Pesa service charge a signed-in user can optionally pay directly to the app's developer. It is unrelated to rent, deposits, agency fees, or mover charges - see the [Payment Boundary](https://github.com/Abdurleone/jakezapp/blob/main/README.md#payment-boundary), which this feature does not cross. JakezApp never holds, routes, or takes a cut of money between users.

For the complete code walkthrough (exact request/response shapes, env var setup) see [Payments.md](https://github.com/Abdurleone/jakezapp/blob/main/docs/dev/Payments.md) in the repo. This page is the high-level summary.

## Why STK push, not custody

Safaricom's M-Pesa STK push always credits whoever owns the paybill/till it's run against - there's no way to have a tenant's STK push land directly in an arbitrary third party's account. A genuinely non-custodial "pay my landlord via M-Pesa" feature would need every landlord to register and configure their own Daraja API credentials, real friction most individual landlords wouldn't have. That's exactly why this feature only ever pays the app operator's own shortcode.

## Flow

`POST /api/support-payments` (authenticated) takes a phone number and amount, normalizes the phone to Daraja's required shape, and triggers the STK push via the app's own Daraja credentials. A `SupportPayment` record is created as `pending`; the frontend polls `GET /api/support-payments/:id` while the user completes the M-Pesa PIN prompt on their phone. Safaricom calls back to a webhook (`POST /api/support-payments/callback`, public since Safaricom's servers carry none of jakezapp's own cookies) with the real result, updating the record to `completed`/`failed`/`cancelled`.

Same "empty = disabled" convention as `VAPID_*`/`GOOGLE_CLIENT_ID`: unset `MPESA_*` credentials make the endpoint 503 instead of calling Daraja with nothing.

## Setup

Register at [developer.safaricom.co.ke](https://developer.safaricom.co.ke) for a free sandbox app to build/test against. A real paybill/till needs Safaricom's own separate business onboarding before production credentials exist. `render.yaml` already declares `MPESA_CONSUMER_KEY`/`MPESA_CONSUMER_SECRET`/`MPESA_SHORTCODE`/`MPESA_PASSKEY`/`MPESA_CALLBACK_URL` as Blueprint vars - see [Live](Live) for what's still pending.
