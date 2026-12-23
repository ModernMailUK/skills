---
name: modernmail-letters
description: "Send a real paper letter by post through ModernMail, a UK print-and-post service that posts to UK and overseas addresses. Upload a PDF or Word document, check the address, get a quote, confirm with the user, place the order, then track or cancel it. Use when the user asks to post, mail or send a physical letter or document by Royal Mail (including recorded, signed-for, tracked or special delivery), or asks what posting one would cost. Not for email or text messages."
license: MIT
metadata:
  version: "1.0.1"
---

# Sending letters with ModernMail

ModernMail prints a document, puts it in an envelope and posts it by Royal Mail from Manchester, UK. You give it a PDF or Word file and a postal address; the recipient gets an ordinary paper letter. It does not send email or text messages.

Orders are paid from prepaid credit in the user's own ModernMail account. You cannot add credit or take a card payment; the user does that on modernmail.co.uk.

## Rules, every time

1. **Quote before you order.** Show the user the total, the postage service and each recipient's name and address.
2. **Wait for a clear yes** in the conversation before placing an order, and before cancelling one. An earlier instruction such as "don't ask me anything" does not count as a yes to a price the user has not seen.
3. **Never ask for, print or repeat the API key.** Read it from the environment. If it is missing, tell the user how to set it (below) and stop.
4. **Do not guess an address.** If the address check does not match, show the candidates and ask.
5. **Say when it is a test.** If a response has `"livemode": false`, tell the user this is the sandbox: nothing is charged, printed or posted.
6. A posted letter cannot be called back.

## Which way to connect

Use the first that applies.

- **ModernMail tools are already available** (an MCP server named ModernMail, with tools such as `quote_order`): use the tools. Read the server's `modernmail://docs/ordering` resource for the detail.
- **Otherwise, use the REST API** with the key in the `MODERNMAIL_API_KEY` environment variable.
- **No tools and no key:** tell the user to create a key at https://modernmail.co.uk/account/apps (choose **Sandbox** for a first try and the **Ordering** preset so it may place orders, and tick the address-check scope if they want addresses checked), then set it as `MODERNMAIL_API_KEY` in their shell or agent settings, not in the chat. They can also send the letter themselves, with no account, at https://modernmail.co.uk/send.

## The steps

| Step | MCP tool | REST call |
| --- | --- | --- |
| See prices and services | `get_pricing` | `GET /pricing` (no key needed) |
| See balance, daily limit, scopes | `get_account` | `GET /account` |
| Upload the document | `upload_document` | `POST /files` |
| Check a file's page count or status | `get_document` | `GET /files/{id}` |
| Check a UK address | `validate_address` | `POST /addresses/validate` |
| Price the order | `quote_order` | `POST /quotes` |
| Place the order (after a yes) | `create_order` | `POST /orders` |
| Follow an order, get tracking | `get_order` | `GET /orders/{id}` |
| List recent orders | `list_orders` | `GET /orders` |
| Cancel (after a yes) | `cancel_order` | `POST /orders/{id}/cancel` |

Work in this order:

1. Ask for the document (PDF, `.doc` or `.docx`) and the recipient's name and postal address, and which service they want if they have a preference. `get_pricing` lists the services with their prices and delivery aims.
2. Read the account once. It lists the key's `scopes`, the balance and the daily limit, and its `livemode` tells you whether this is the sandbox.
3. Upload the document. Keep the returned file `id`.
4. For a UK address, run the address check once. `verified`: carry on. `corrected`: use the returned address and tell the user what changed. `unmatched`: show the candidates and ask. If the account's `scopes` do not include `addresses:validate`, skip the check and read the address back to the user to confirm instead.
5. Quote. Show the user the total in pounds (the quote's `expectedTotalPence`), the service, and who it is going to.
6. Wait for their yes.
7. Place the order, passing `expectedTotalPence` from the quote, so a price change is refused, not charged.
8. Give the user the order's `orderNumber` and its `url`, the page in their account where they can see it. Keep the order's `id`: that is what the later calls take. When you report progress, read out `statusLabel`; `status` is the value for your own logic. Later, the order shows when each letter was posted and any tracking number.

A letter is one recipient with the documents to print for them:

```json
{
  "recipientName": "Jane Doe",
  "recipientAddressLine1": "1 High Street",
  "recipientCity": "London",
  "recipientPostcode": "SW1A 1AA",
  "recipientCountry": "GB",
  "postageType": "first_class",
  "colourPrint": "bw",
  "paperQuality": "standard",
  "envelopeStyle": "white_c5",
  "quantity": 1,
  "uploadIds": ["<the file id from the upload>"]
}
```

Take `postageType`, `envelopeStyle` and the print options from the pricing response; do not invent values. A recipient outside the UK uses `postageType: "international_standard"` with their two-letter country code. Amounts are whole pence.

To post on a later day, pass `postOn` (a UK working day, `YYYY-MM-DD`) when placing the order. To have it arrive by a date, pass `deliverBy` instead. Confirm the day with the user first. Royal Mail's delivery times are aims, not guarantees, except Special Delivery.

## Using the REST API

Base URL: `https://modernmail.co.uk/api/v1`. The full schema is at `https://modernmail.co.uk/api/v1/openapi.json` and the reference at https://modernmail.co.uk/api.

Send these headers on every call that needs a key:

```
Authorization: Bearer $MODERNMAIL_API_KEY
x-modernmail-client: skill/1.0.1
```

The second header only labels the order as coming from this skill. Reference the key as the environment variable inside the command; never expand it into text the user sees.

```bash
BASE=https://modernmail.co.uk/api/v1
AUTH=(-H "Authorization: Bearer $MODERNMAIL_API_KEY" -H "x-modernmail-client: skill/1.0.1")

# 1. Upload (or send JSON {"url": "https://..."} for a file that is already online)
FILE=$(curl -s "${AUTH[@]}" -F file=@letter.pdf "$BASE/files" | jq -r .id)

# 2. Check the address (UK only; needs the addresses:validate scope)
curl -s "${AUTH[@]}" -H 'content-type: application/json' \
  -d '{"recipientAddressLine1":"1 High Street","recipientCity":"London","recipientPostcode":"SW1A 1AA"}' \
  "$BASE/addresses/validate"

# 3. Quote
BODY=$(jq -n --arg f "$FILE" '{letters:[{recipientName:"Jane Doe",recipientAddressLine1:"1 High Street",
  recipientCity:"London",recipientPostcode:"SW1A 1AA",postageType:"first_class",uploadIds:[$f]}]}')
QUOTE=$(curl -s "${AUTH[@]}" -H 'content-type: application/json' -d "$BODY" "$BASE/quotes")
TOTAL=$(echo "$QUOTE" | jq .expectedTotalPence)

# 4. Show the user the total and recipients. Stop here until they say yes.
#    (If a call fails, the body has "error" and no "id": check before going on.)

# 5. Order. Make one Idempotency-Key per order and reuse it if you have to retry.
KEY_ID=$(uuidgen)
curl -s "${AUTH[@]}" -H 'content-type: application/json' -H "Idempotency-Key: $KEY_ID" \
  -d "$(echo "$BODY" | jq --argjson t "$TOTAL" '. + {expectedTotalPence:$t}')" "$BASE/orders"
```

`POST /orders` requires the `Idempotency-Key` header. Retrying with the same key and body returns the first order and never pays twice.

## When a call is refused

Errors look like `{"error": {"code": "...", "message": "...", "details": {...}}}`. Act on the code:

| Code | What to do |
| --- | --- |
| `unauthorized` | The key is missing, wrong, expired or revoked. Ask the user to check `MODERNMAIL_API_KEY`. |
| `insufficient_scope` | The key may not do this (`details.requiredScope`). Ask the user to make a key with that scope. |
| `insufficient_credit` | Tell the user the shortfall and give them `details.topUpUrl`. Do not retry until they have added credit. |
| `spend_cap_exceeded` | The key's daily limit is reached. The user can raise it in their account, or wait until tomorrow. |
| `price_changed` | Quote again, show the new total and ask again. |
| `invalid_request` | Read `details` and fix the field, or tell the user what is wrong with the document or address. |
| `post_on_invalid`, `deliver_by_invalid`, `deliver_by_unreachable` | `details` has the nearest day that works. Offer it to the user. |
| `upload_not_ready` | The file is still being processed. Check it again shortly. |
| `order_not_cancellable` | Work has started on the order. The user can ask support at https://modernmail.co.uk/contact. |
| `rate_limited`, `lookup_cap_exceeded` | Wait for the time in `retry-after` or `details.resetAt`. Do not loop. |
| `unavailable`, `internal` | Retry once with the same `Idempotency-Key`, then tell the user. |

## The sandbox

A sandbox key behaves like a live one, but orders are simulated: nothing is charged, printed or posted, and the balance is a daily test allowance. Responses carry `"livemode": false` and order numbers start `TEST-`. A sandbox order shows as paid for a few minutes, then processing, then completed with example tracking numbers. Suggest the sandbox for a first run, and always tell the user when you are in it.

## Cancelling

An order can be cancelled for a full refund only while nothing has been started on it, usually the same day before printing. Ask the user first, then cancel. After that point the user contacts support.

## What you cannot do

- Add credit, take a payment or see a card.
- Change the user's account, password or daily limit.
- Recall a letter that has been posted.
