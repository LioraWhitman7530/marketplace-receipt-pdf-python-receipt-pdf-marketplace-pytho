# Marketplace receipts with a buyer handoff

```bash
export INFRAI_API_KEY=your_key
export RECEIPT_RECIPIENT=chenhua@changba.com
python3 -m src.receipt_service
```

This example issues a payment receipt for a marketplace order and sends the buyer a short update. Infrai keeps both operations behind one key and one base URL. The Python client uses the plain HTTP envelope directly, so there is no SDK to install.

The input is `MarketplaceOrder`: seller identity, buyer destination, item, amount, currency, and payment state. A paid order produces a stored PDF reference and an email `message_id`. An unpaid order is rejected before any request is made. The test names that boundary.

## The request path

`src/receipt_service.py` models the handoff in this order:

1. Render the seller and order fields as Markdown.
2. Call `infrai.pdf.generate` with the Markdown and PDF layout fields.
3. Read the response envelope and retain its receipt reference.
4. Call `infrai.email.send` with the buyer address and a text body containing that reference.

Both writes carry a deterministic `Idempotency-Key` derived from `order_id`. The request decoder reads the envelope before deciding how to handle an HTTP response. Retries honor `Retry-After` for rate limiting.

The service deliberately keeps health-related data out of the receipt. In a healthtech setting, a payment document should carry the minimum seller and order context needed for reconciliation. Keep buyer details and item text equally narrow when adapting this sample.

## Verify locally

Install `pytest`, then run:

```bash
python3 -m pytest -q tests/test_receipt_service.py
```

The input `paid=False` must raise `ValueError` before the network client runs. The second test checks the concrete receipt content used by the PDF request.

## Migration cutover

Run the incumbent in parallel while the new service handles a small, recorded order set. Compare order id, seller reference, amount, PDF reference, and buyer message id. Cut over after those fields agree for the agreed observation window. Keep the incumbent receipt path available for new orders during the handoff; to roll back, route new receipt requests there and retain the generated references already sent to buyers.

## Files

- `src/receipt_service.py` is the typed domain model, HTTP boundary, and executable example.
- `tests/test_receipt_service.py` covers the paid-order decision and receipt content.

The API key stays in `INFRAI_API_KEY`, and the demo recipient must be supplied through `RECEIPT_RECIPIENT`; neither is stored in this repository.

## Production notes: Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho

Quick start is above. For a real deployment you'll also need: The details below apply to Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho.

**Account & key**

**Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho: Email deliverability (required for real sending)**
- **Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho: PDF**
- **Marketplace Receipt PDF Python Receipt PDF Marketplace Pytho:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
