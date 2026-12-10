# Cart send

`send_qogita_cart_lines` and `get_qogita_cart_send` return the same shape: the outcome of one send of lines to the seller's Qogita cart, for one supplier, found again by its `send_ref`.

## Status

| `status` | What it means | What to tell the seller |
|---|---|---|
| `in_progress` | The send carries on in the server. The counts, `supplier` and `no_invoice_count` are `null`, and every line is `pending`. | Nothing yet. Read the send again with `get_qogita_cart_send` and the `send_ref`, a few seconds later. |
| `sent` | Every line was accepted. | The lines are in the cart. Give the subtotal and the state of the minimum order. |
| `partial` | Some lines were accepted, others were rejected or not sent. | Which lines are in the cart, which are not and why. |
| `failed` | No line was accepted. | Nothing changed in the cart. Give the reasons, and `failure_reason` when it is set. |
| `uncertain` | An answer of Qogita was lost: some lines may be in the cart. | Ask the seller to check the cart on Qogita. Sending the same lines again replaces the quantities, it never doubles them. |

The counts `accepted_count`, `rejected_count` and `uncertain_count` always cover the whole send, whatever the page.

## Lines

Each line has a `status`:

- `pending`: no outcome yet, while the send is `in_progress`.
- `accepted`: the line is in the cart; `units` is the quantity Qogita kept and `unit_price` its price.
- `rejected`: the line is not in the cart; `reason` says why.
- `uncertain`: the line may be in the cart; the seller checks it on Qogita.

`units` is `null` while a line is `pending` or `uncertain`: the quantity kept is not known. `requested_units` is what you asked for.

The values of `reason`:

- `insufficient_stock`: the supplier has fewer units; `available_units` gives them when known.
- `invalid_quantity`: the quantity does not fit the supplier's bundle size (`bundle_size`).
- `offer_unavailable`: the supplier no longer offers this product.
- `supplier_unavailable`: the supplier is not available at the moment.
- `supplier_not_found`: Qogita does not know this supplier.
- `cart_line_limit_reached`: the cart cannot take more lines.
- `not_sent`: the line was not sent, because the send stopped before it.

The lines come problems first: `uncertain`, then `rejected`, then `accepted`, then `pending`, then in the order you sent them. They are paginated: `page`, `page_size`, `total` and `has_more`. With `get_qogita_cart_send`, pass `line_status` to read only the lines of one status.

## Supplier and minimum order

`supplier` is the state of this supplier in the cart, read again after the send: `subtotal`, `minimum_order`, `minimum_reached`, `missing_amount`, and whether the supplier `requires_down_payment`.

- `supplier` is `null` when the cart could not be read again, or holds no line of this supplier.
- `minimum_known` false: the state of the minimum order is unknown. Never say it is not reached.
- `minimum_reached` is `null` when Qogita gives no minimum order.
- `missing_amount` is what is missing to reach the minimum order. It is `null` when the minimum is reached or unknown.
- `amounts_available` false: the account's currency is not supported, and every amount is `null`.

## Changes

`changes` lists the cart lines of this supplier whose price or stock moved since they entered the cart: `before` is the line as it entered, `after` is the offer now, and `kinds` says what moved.

- `changes_known` false: the changes were not read. An empty `changes` then means unread, never no change.
- `changes_truncated` true: the list is cut. Tell the seller to check the other lines on Qogita.

`no_invoice_count` is the number of accepted lines without a supplier invoice. `null` means the invoice mentions were not read.

## When nothing left

A `failed` send with a `failure_reason` sent nothing to Qogita:

- `rate_limited`: the limit of calls to Qogita was reached. Wait `retry_after_seconds` when it is set, then the seller may ask again.
- `unavailable`: Qogita did not answer. Retry later.
- `not_connected` or `reconnect_needed`: the account was disconnected meanwhile. Send the seller to Settings → Integrations → Qogita.

## An interrupted send

A send that stayed `in_progress` for more than three minutes is returned `uncertain`, with `failure_reason` `interrupted`, and every line `uncertain`. The server that led it stopped. Ask the seller to check the cart on Qogita. A new send of the same lines replaces the quantities, it never doubles them.
