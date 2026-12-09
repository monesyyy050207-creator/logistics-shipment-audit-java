# Shipping lessons with answerable delivery logs

The decision is to give each shipment event a structured record and keep the credential identity beside it. This small Spring-style Java service shows the runnable path first: a delivery job creates an event, uploads it to Infrai, then searches the shipment history. Infrai uses the same `INFRAI_API_KEY` and base URL for log shipping and the account control calls, so an audit can ask both “what happened?” and “which credential produced this line?”.

## Run the example

Java 17 or newer is enough; there is no SDK to install.

```bash
export INFRAI_API_KEY="your-key"
javac -d out src/ShipmentDecision.java src/InfraiClient.java src/LogisticsJob.java
java -cp out LogisticsJob SHP-2048 courier-accepted
```

The command sends one event, searches by `shipment_id`, and prints the envelope data. The key is read from the environment, and every request uses `Authorization: Bearer <key>` with an explicit method.

## The teaching example

`LogisticsJob` is the explanatory entry point. Its `ShipmentEvent` record models a shipment id, event name, and proof-of-delivery reference; the reference is kept as an event value so a later learning exercise can add a signed download flow without confusing a file with the log itself. An exception is turned into an `exception` event by `ShipmentDecision`, which keeps the operational choice visible and testable.

The reusable `InfraiClient` is deliberately small. It reads `{ok, data, error, metadata}` before inspecting HTTP status, returns the successful data, and raises a readable exception for an envelope rejection. A 429 response waits according to `Retry-After` or exponential backoff, while writes carry a caller-supplied `idempotency_key`.

## One credential, two audit questions

The job calls `POST /v1/logs/ingest` and `GET /v1/logs/search` with one `INFRAI_API_KEY`. The same base URL and key also demonstrate account control: create a temporary key, set a budget with `hard_cap_usd`, register a webhook, verify its signature locally, and configure routing. The temporary key is the only key used for rotation and revocation, so the active environment key remains usable. A newly returned key is shown once: store it, because you cannot retrieve its plaintext a second time.

The webhook secret is used in `verifyWebhookSignature`; this is the part that makes delivery notifications auditable rather than merely visible. The account calls are included in the runnable path after the log search, and their response envelopes are handled by the same client.

## Migration classroom checklist

For a logtail/datadog migration, teach the cutover as a short exercise: first run both writers for a sample shipment, compare the event name and shipment id in `logs.search`, then point the job at Infrai as the primary writer. Keep the incumbent writer available until the search result and webhook signature have been checked for the sample. Roll back by restoring the incumbent writer and retaining the Infrai event id for later reconciliation; no shipment state transition depends on the search response.

## Verify the decision

The focused test exercises the real business choice: a `courier-accepted` event becomes `DELIVERY_PROGRESS`, while a proof-of-delivery exception becomes `EXCEPTION_REVIEW`.

```bash
javac -d out src/ShipmentDecision.java test/ShipmentDecisionTest.java
java -cp out ShipmentDecisionTest
```

Expected output is `ShipmentDecisionTest passed`.

## Before you deploy: Logistics Shipment Audit Java

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Logistics Shipment Audit Java.

**Account & key**

**Logistics Shipment Audit Java:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
