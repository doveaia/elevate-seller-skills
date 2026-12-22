---
name: elevate-seller-qogita-sourcing
description: Source products on Qogita for a seller with the Elevate Seller MCP tools - check the connected Qogita account, read the offers of a product, follow suppliers, read their catalogue, prepare a basket and, only when the seller asks for it, put lines in the seller's Qogita cart. Use when asked where to buy a product, to compare Qogita offers, to follow a supplier, to prepare a purchase or to check a Qogita order.
---

# Elevate Seller Qogita sourcing

This skill lets you work with the seller's own Qogita account through Elevate Seller: read offers, follow suppliers, prepare a basket and fill the seller's cart. You never order and you never pay: the seller checks out on Qogita.

## When to use

- The seller asks where to buy a product, or asks for the Qogita offers of a product given by barcode.
- The seller asks to follow a supplier, to read a supplier's catalogue or to prepare a basket.
- The seller asks you to put products in the Qogita cart.
- The seller asks about a Qogita order, a delivery or an invoice.

## When not to use

- To connect or disconnect the Qogita account: the seller does it in Elevate Seller, under Settings → Integrations → Qogita.
- To order, check out or pay: no tool does it.
- To remove a line from the cart: no tool does it. The seller removes it on Qogita.
- To judge whether a product is worth buying: use the product analysis skill of this server.

## Tools

Reading tools. Any API key.

- `get_qogita_account`: whether the Qogita account is connected, its country, whether its currency is supported, how many suppliers are followed.
- `get_qogita_offers`: the Qogita offers of one product, by barcode.
- `get_qogita_supplier_follow`: whether a supplier is followed and how far its catalogue is prepared.
- `list_suppliers`: the suppliers the seller has a catalogue for, with their follow status.
- `list_supplier_catalog`: the catalogue of one supplier, line by line.
- `suggest_supplier_basket`: the products the application proposes to reach a target amount at one supplier.
- `get_qogita_cart`: what the cart already holds for one supplier.
- `get_qogita_cart_send`: the outcome of a cart send, by its `send_ref`.
- `list_qogita_orders` and `get_qogita_order`: the seller's orders, then one order.
- `get_business_rules`: the seller's own rules.
- `list_sellable_brands`: the brands the seller's Amazon account can sell, page by page.

Writing tools. A read-write API key.

- `follow_qogita_supplier`, `rename_qogita_supplier`, `unfollow_qogita_supplier`: manage the followed suppliers.
- `send_qogita_cart_lines`: put lines of one supplier in the seller's cart.

Every tool of this skill is free: none uses an analysis of the monthly quota. Every call counts against the rate limit of the API key.

## Procedure

1. Read `get_qogita_account` first, once per session.
   - `status` `connected`: carry on.
   - `status` `none` or `reconnect_needed`: relay `seller_action` to the seller, send the seller to Settings → Integrations → Qogita, and stop. Never ask the seller for the e-mail or the password of the Qogita account.
2. For one product, read `get_qogita_offers` with the barcode as `identifier`.
   - `source` `live`: the offers were just read. `source` `stored`: they are the last known ones. Always tell the seller which, with the date in `as_of`.
   - `connection` `none`: no account is connected. Relay `seller_action`.
   - `code_recognised` false: Qogita does not know this barcode. It is not an outage.
   - Never present a stored price as today's price.
3. For one supplier, read `get_qogita_supplier_follow`.
   - Follow it with `follow_qogita_supplier` only when the seller wants it.
   - Then read `get_qogita_supplier_follow` again until `status` is `ready`. Wait at least ten seconds between two reads.
   - `no_offers` and `failed` are final: tell the seller.
4. Read the catalogue with `list_supplier_catalog`.
   - Read the seller's rules with `get_business_rules`. When they ask for offers with a supplier invoice only, pass `with_invoice_only` true.
   - When the seller wants only brands they can sell on Amazon, read `list_sellable_brands`, then pass one of these names as `brand`. Pass `category` when they want one Amazon category. Read the next `page` while `has_more` is true.
   - The list sums up the products verified so far. It does not prove that a given product may be sold, and a missing brand is not a forbidden brand. Before a purchase, check the product with `check_product_eligibility`.
5. To prepare a basket, call `suggest_supplier_basket`.
   - Pass the supplier's minimum order as `target_amount`, and in `selected` the lines the seller already chose.
   - Present the proposal. The seller chooses. The suggestion puts nothing in the cart.
6. Before sending, read `get_qogita_cart` for this supplier.
   - Tell the seller what the cart already holds, and that the quantities you send replace the ones in the cart.
7. Call `send_qogita_cart_lines` only when the seller asked for it, for this supplier and these lines.
   - One supplier per call. Each line is a barcode and a number of units.
   - Never send to test. After a refusal, send again only where the table of refusals below allows it.
8. Report the outcome to the seller, line by line.
   - The accepted lines, the rejected lines with their `reason`, the subtotal, whether the minimum order is reached or the `missing_amount`, the `changes` of price or stock, and the lines without a supplier invoice (`no_invoice_count`).
   - `status` `in_progress`: the send carries on in the server. Read it with `get_qogita_cart_send` and the `send_ref`, a few seconds later.
   - `status` `uncertain`: an answer of Qogita was lost. Ask the seller to check the cart on Qogita. Sending again replaces the quantities, it never doubles them.
   - Give the seller the `cart_url`: the seller checks out and pays there.
9. For the orders, read `list_qogita_orders`, then `get_qogita_order`.
   - `available` false is not an empty list: the orders could not be read. Say why with `reason`, never that there are none.
   - The documents are listed, not served: the seller downloads them in Elevate Seller, on the Qogita orders page.

## Refusals

A refusal carries a `code`, a `message` and an `action`. Always relay the `message` and the `action` to the seller.

| Code | What to do |
|---|---|
| `qogita_disabled` | Stop. Tell the seller the Qogita tools are closed for now. Do not retry. |
| `qogita_not_connected` | Send the seller to Settings → Integrations → Qogita. Ask for no credential. |
| `qogita_reconnect_needed` | The same: the seller reconnects the account in the application. |
| `qogita_unavailable` | Nothing was sent. Retry later. |
| `qogita_rate_limited` | Wait `retry_after_seconds` when it is given, then call again. |
| `qogita_send_in_progress` | A send to this supplier is running. When the `message` gives its `send_ref`, read it with `get_qogita_cart_send`. When it gives none, read the cart with `get_qogita_cart`, or retry later. |
| `catalogue_stale` | No suggestion on an out-of-date catalogue. Wait for the next refresh of the followed supplier. |
| `write_key_required` | Tell the seller a read-write key is needed. Do not retry. |
| `invalid_argument` | Correct the argument the `message` names, then call again. |
| `not_found` | The supplier is not followed, or the order or the send does not exist. |
| `subscription_required` | Stop. Tell the seller to subscribe. Do not retry. |
| `rate_limited` | Wait `retry_after_seconds`, then carry on. |
| `timeout` | Wait `retry_after_seconds` and retry once. On `send_qogita_cart_lines`, a `timeout` means nothing was recorded and nothing was sent: you may send again. |
| `internal_error` | Retry later. If it keeps happening, tell the seller. |

Orders can also be unavailable without a refusal: `list_qogita_orders` and `get_qogita_order` then answer `available` false with a `reason`. Say the orders could not be read, never that there are none. On `missing_capability`, tell the seller to reconnect the Qogita account in Settings → Integrations → Qogita: the connected account lacks the right to read orders. On `unavailable` or `rate_limited`, retry later.

## Rules

- Invent nothing. Every price, stock, minimum order and outcome you give comes from what the server returned in this session.
- A `null` value is unknown. Never read it as zero, as no or as false.
- Put lines in the cart only on the seller's explicit request for this supplier and these lines.
- You cannot remove a line, order or pay. Say so, and send the seller to Qogita.
- Never ask for, store or repeat a Qogita login, password or key.
- Never copy a price, a minimum order or a business rule from memory: read it again.
- The seller receives an alert in the application after a cart send that may have changed the cart. Tell the seller what you sent anyway.

How to read the outcome of a cart send, field by field, is in `references/cart-send.md`.
