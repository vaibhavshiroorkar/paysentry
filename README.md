# PaySentry

[![tests](https://github.com/vaibhavshiroorkar/paysentry/actions/workflows/ci.yml/badge.svg)](https://github.com/vaibhavshiroorkar/paysentry/actions/workflows/ci.yml)

What happens if a checkout times out and the customer tries again?

PaySentry is a Python card payments API built with FastAPI, PostgreSQL and Redis.
It uses idempotency keys to recognize retries and a double-entry ledger to record where the money went.

**[Try the payment console](https://paysentry-demo.onrender.com/)** with a test card. No real money moves.
The server can take a minute to start.

1. Authorize INR 500. Choose **Replay request** and check that the payment ID stays the same.
2. Capture INR 400 and refund INR 150. The merchant balance should be INR 250.
3. Choose **Verify ledger**. Each transfer should have two entries that cancel out.

![PaySentry console walkthrough with sample responses showing a retry, capture, refund and ledger check](docs/screenshots/replay.gif)

The walkthrough uses sample responses. The live console uses simulated gateways or Stripe in test mode.
[View the final screen](docs/screenshots/demo.png) or [read the test for this flow](tests/test_demo.py).

**Try a change in your fork.** In the demo lifecycle test, replay the original authorization after the refund.
Check that the merchant still has INR 250 and the ledger still has four entries. [Run the tests](#run-the-tests).

## Run it

You need Docker and [uv](https://docs.astral.sh/uv/).

```sh
docker compose up --build
```

This starts the API on port 8000, Postgres, Redis and three mock card gateways. API docs are at `http://localhost:8000/docs`.

For local Python, PowerShell examples, configuration, and schema migrations, see the [development guide](docs/development.md).
It also shows how to run the browser demo, which walks one payment from authorization to balanced ledger entries.
The [hosting guide](docs/hosting.md) deploys that demo on Render's and Neon's free plans.
Keep valuable data out of the disposable development databases.

## Try a payment

From a second terminal (bash, with `jq`):

```sh
KEY=$(curl -s localhost:8000/merchants -H 'X-Admin-Key: dev-admin-key' \
  -H 'content-type: application/json' -d '{"name":"Acme"}' | jq -r .api_key)
AUTH="Authorization: Bearer $KEY"

# Authorize 500 rupees without capturing.
P=$(curl -s localhost:8000/payments -H "$AUTH" -H 'Idempotency-Key: order-1' \
  -H 'content-type: application/json' \
  -d '{"amount_minor":50000,"currency":"INR","capture_method":"manual",
       "card":{"number":"4242424242424242","exp_month":12,"exp_year":2030,"cvc":"123"}}' | jq -r .id)

# Capture 400, then refund 150. Run either line twice: the second call is replayed, not repeated.
curl -s localhost:8000/payments/$P/capture -H "$AUTH" -H 'Idempotency-Key: cap-1' \
  -H 'content-type: application/json' -d '{"amount_minor":40000}'
curl -s localhost:8000/payments/$P/refunds -H "$AUTH" -H 'Idempotency-Key: ref-1' \
  -H 'content-type: application/json' -d '{"amount_minor":15000}'

curl -s localhost:8000/balance -H "$AUTH"
curl -s localhost:8000/internal/reconciliation -H 'X-Admin-Key: dev-admin-key'
```

Other test cards (declines, failing refunds) are listed in [payments.md](docs/design/payments.md#test-cards).

## Run the tests

```sh
docker compose up -d db redis
uv run python -m pytest
```

The tests make their own disposable `paysentry_test` database.
Application clients check reconciliation at teardown, except when a test deliberately inspects a mismatch.
A few of the things they fire at the API:

- 50 copies of one transfer at once. One transfer happens, and the other 49 get the stored answer.
- 50 spends of 30 from a balance of 100. Exactly 3 go through.
- 100 transfers A->B and B->A at once. None deadlock.
- 20 refunds of 100 against a 1000 capture. Exactly 10 go through.
- A gateway timeout during authorization, capture, void or refund, and a crash after the gateway acted on an authorization, capture or refund. A background job asks the gateway what happened and finishes the operation once.

## How it works

The [documentation index](docs/README.md) links the setup guide, architecture, API reference, operations, and tests.
The design docs go into more detail:

- [payments.md](docs/design/payments.md): the payment lifecycle, idempotency keys and card data
- [gateways.md](docs/design/gateways.md): talking to gateways, including Stripe in test mode, and what to do when one doesn't answer
- [routing.md](docs/design/routing.md): picking a gateway, circuit breakers and failover

## Layout

```
app/
  ledger.py       transfers: claim the key, lock rows, write entries
  payments.py     create, capture, void, refund
  connectors/     one per gateway API: two mocks and Stripe
  recovery.py     settles payments whose gateway outcome is unknown
  routing.py      rules, circuit breakers, success-rate ranking
  contextual.py   experimental LinUCB routing, off unless ROUTING_STRATEGY=contextual
  migrations/     numbered schema changes, each applied once
  routes/         HTTP layer
gateway/          mock card gateway
tests/
scripts/
  simulate_routing.py
```
