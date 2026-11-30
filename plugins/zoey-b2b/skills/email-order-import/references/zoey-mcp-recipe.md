# Zoey MCP recipe

The Zoey MCP exposes five generic tools. You find an endpoint with `zoey_search_endpoints`, check it with `zoey_describe_endpoint`, and run it with `zoey_read` (GET), `zoey_write` (create/update) or `zoey_delete` (never used in run mode). Bodies are JSON keyed by parameter name; key order doesn't matter.

**Always run `zoey_describe_endpoint` before the first write to an endpoint in a run** and follow its `example_body` and `notes` if they differ from this file. The endpoint IDs and body shapes below were taken from the Zoey MCP endpoint catalog, but the server is the source of truth.

Items marked **[verify]** have not been confirmed on a live store yet. Confirm them in the setup dry run before relying on them.

## Lookups (zoey_read)

| Need | Endpoint | Inputs |
|---|---|---|
| Customer by email | `customers_get_all` | `query: {"filters[email]": "<email>", "limit": 5}` |
| Company accounts a customer belongs to | `accounts_customer_get_all` | `query: {"customer_id": "<id>"}` |
| List/search accounts | `accounts_get_all` | `query: {"limit": 50, "page": 1}`, then match by name. Cache the list for the run. |
| One account (customers, locations, payment/shipping methods) | `accounts_get` | `query: {"id": "<account id>"}` |
| Saved addresses for an account location | `accounts_addresses_get_all` | `query: {"location_id": "<id>"}` |
| Customer's own addresses | `customers_addresses_get_all` | `path_params: {"customerId": "<id>"}` |
| Product by exact SKU | `catalog_products_get_2` | `path_params: {"productSku": "<sku>"}`. URL-encode SKUs with spaces or slashes. |
| Products by another attribute (UPC, part number) | `catalog_products_get_all` | `query: {"filter[0][attribute]": "<attr>", "filter[0][in][0]": "<value>", "limit": 5}` |
| Draft / order / quote attributes | `attributes_get_all` | `path_params: {"entity_type": "order"}`. `order` and `quote` return the same set (drafts, orders and quotes share one attribute set); each attribute's `quote_*` fields say whether it applies to quotes and whether it is required there (`quote_is_required`). |
| Customer (contact) attributes | `attributes_get_all` | `path_params: {"entity_type": "customer"}`. Check `required_in_forms` for required fields. |
| Account attributes | `attributes_get_all` | `path_params: {"entity_type": "account"}` (also `account_address`, `customer_address`) |
| Account contact roles | `accounts_roles_get_all` | none |
| Shipping methods available on a cart | `cart_shipping_get` | `query: {"cartId": "<quote id>"}` |
| Payment methods enabled in the store | `attributes_settings_payments_get_all` | none |
| Existing drafts (duplicate check) | `cart_draft_order_get` | none; compare draft names / external IDs |
| Recent orders (duplicate check) | `orders_get_all` | `query: {"order[created_at]": "desc", "limit": 50}` |

Product matching rules:
- Exact match only. `catalog_products_get_2` with the SKU as a string, leading zeros included.
- If the configured match field is not the SKU, use `catalog_products_get_all` with the configured attribute.
- 0 results or more than 1 result = unmatched line. Never pick the "closest" product.
- Configurable products need their child options (`super_attribute`) set; if the document doesn't say which option, the line is unmatched.

## Building a cart (zoey_write)

1. **Create the cart**: `cart_create`
   ```json
   {"data": {"store_id": "1", "quote_currency_code": "USD", "quote_name": "Email 6627036 – Acme Inc"}}
   ```
   Keep the returned quote ID.

2. **Set the customer and company location**: `cart_customer_set`
   ```json
   {"quoteId": "<id>", "customerData": {"mode": "customer", "customer_id": "<customer id>", "company_location_id": "<location id>"}}
   ```
   The note on this endpoint: use `company_location_id`, not `companyLocationId`. The order uses the cart's company location.

3. **Set addresses**: `cart_address_set`
   ```json
   {"quoteId": "<id>", "customerAddressData": [
     {"mode": "billing", "address_id": "<saved address id>"},
     {"mode": "shipping", "address_id": "<saved address id>"}]}
   ```
   A one-off ship-to that isn't saved on the account is supported: pass the address fields instead of `address_id` (`firstname`, `lastname`, `company`, `street` [array], `city`, `region`, `postcode`, `country_id`, `telephone`). Check `zoey_describe_endpoint` for the exact field names. Only save the address to the account if the config says so.

4. **Add products**: `cart_products_add`
   ```json
   {"quoteId": "<id>", "productsData": [{"product_id": "1177", "qty": "312"}]}
   ```
   `product_id` is the Zoey product ID from the lookup, not the SKU. Only send `custom_price` if the config's pricing source is `document`.

5. **Payment**: `cart_payment_set`
   ```json
   {"quoteId": "<id>", "paymentData": {"method": "purchaseorder", "po_number": "<PO from document>"}}
   ```

6. **Shipping** (if configured): read the available methods with `cart_shipping_get`, then `cart_shipping_set`
   ```json
   {"quoteId": "<id>", "shippingMethod": "<method code>"}
   ```

7. **Order attributes**: `cart_attributes_set`
   ```json
   {"cartId": "<id>", "attributeData": {"<source attribute code>": "Email import (Claude)", "<external id attribute code>": "6627036"}}
   ```
   Note this endpoint's example uses `cartId`, not `quoteId`. Check `zoey_describe_endpoint`.

8. **Internal comment with the email**: `cart_comments_add`. Put the review note first, then the original email: sender, recipients, date, subject and the full body text (strip signatures' images and quoted reply chains only if the config says so). If the body is very long, split it over several comments rather than cutting it off.
   ```json
   {"quoteId": "<id>", "commentData": {"zoey_order_comment": "<review note>", "customer_note_notify": false}}
   ```
   Use `zoey_order_comment` (internal). Do not put internal notes in `customer_note`.

8b. **Attach the source files** to the record: every attachment it was built from, plus the email itself as `.eml` if the config says so. Do this after the record exists.
   - Find the endpoints with `zoey_search_endpoints` ("attachments") and describe the one you need before the first call:
     - draft / cart: `cart_attachments_add`
     - quote: `quotes_attachments_add`
     - placed order: `orders_attachments_add`, using the order's **internal ID** (entity ID), not the order number.
   - Run it with `zoey_write`. Each file needs `file_name` (the original name) and `file_content` (base64). Zoey reads the file type from the content; don't send a type.
   - Check each file's result. A refused file comes back with `success: false` and a reason. Don't retry a refused file; list it with the reason in the comment and the run summary.
   - Size: files up to about 7 MB work. Base64 makes the call larger and slower, so only attach the files the config asks for (e.g. skip the .eml or signature images unless wanted). If a file is over the limit, note it as "not attached (too large), in source email".
   - If the attachment endpoints don't exist on this store (older MCP), list every attachment (name, size, type) in the comment and report "attachments not uploaded" in the run summary.

## Creating a quote instead (when the config's action is `quote`)

Quotes use the `quotes_*` endpoints with the same shape as the cart: `quotes_create`, `quotes_customer_set`, `quotes_address_set`, `quotes_products_add`, `quotes_payment_set`, `quotes_shipping_set` (or `quotes_shipping_set_custom`), `quotes_attributes_set`, and `quotes_comments_add` (review note + email contents) with `is_private_comment: true` and `send_email: false`. Then set the quote status from the config (`quote.status`). Default statuses are Created, Quote Pending, Quote Available, Open Change Request, Quote Accepted, On Hold, Converted to Order, Quote Expired and Quote Canceled; stores can add their own. Use `zoey_describe_endpoint` on `quotes_update` to find how the status is set. Do **not** call `quotes_submit` or `quotes_convert` unless the config says to, because submitting can notify sales reps and the customer.

## Adding an unknown sender as a contact (auto-add policy only)

Only when the config's `unknown_sender_policy` is `auto-add` and the account was identified with certainty.

1. Check again that no customer has this email (`customers_get_all` with `filters[email]`).
2. Create the customer: `customers_create`
   ```json
   {"customerData": {"firstname": "<from email signature or name>", "lastname": "<…>", "email": "<sender>", "group_id": <config group>}}
   ```
   Set `zoey_customer_confirmation` explicitly:
   - `1` = bypass: the account is confirmed and **no email is sent**. Use this by default.
   - `2` = email: sends the confirmation email (if the store requires confirmation) or the welcome email. Only use it if the config's `send_invite_to_new_contacts` is true.
   **The MCP's example body for `customers_create` uses `2`, so never copy the example value.** Also never call `customers_invite_email_send_email`. Leave out `password`. If the sender's name is unknown, use the part of the email before the @ and note it in the summary.
3. Link the customer to the company account: `accounts_update` with `companyId` and `companyData.customers: [{"customer_id": "<new id>", "role_id": "<config contact role>"}]`. This adds to the account's contacts; it doesn't replace them. The role must be a non-main-contact role (the API rejects a main-contact role for an additional contact). Get role IDs from `accounts_roles_get_all`. Fill any required customer attributes from the config's defaults.
4. Report every contact you added in the run summary.

## Errors
- HTTP 400 with `Missing parameter "x"`: add the parameter (see describe).
- `Unknown filter field "x"`: the filter isn't supported on that endpoint; fall back to listing and matching.
- Anything else after one retry: stop on that email, report how far you got, mark it needs-review.
