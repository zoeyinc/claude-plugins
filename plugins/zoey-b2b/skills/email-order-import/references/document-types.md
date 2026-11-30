# Kinds of email

Every business receives different kinds of email. The merchant's own kinds, and what each becomes in Zoey, are defined in their rulebook during setup Step 4; that always wins. The common kinds below help you recognise and describe what you see in samples.

An order inbox rarely holds only one kind of document. Classify every email and every attachment before doing anything: the type decides how the record is labelled and which rules apply. The config decides what each type becomes in Zoey (draft, order, quote, or occasionally skip); this file explains how to recognise them.

## outbound_order_request
A request for the merchant to ship goods to someone. This is what usually becomes a draft.

Signs: an order ID, a ship-to name and address, lines with SKU/item and quantity, often a ship-via or delivery date. It can be a CSV/Excel export, a filled-in order form (often a scanned PDF), or plain text in the email body.

Watch for:
- **One file, several orders**: group rows by the order ID column. Each group is a separate cart.
- **One row per batch/lot**: the same SKU repeated with quantity 1 and different batch numbers. Combine into one line if the config says so and list the batches in the comment.
- **Columns used for something else**: e.g. a "Ship Acct Number" column that actually holds a pallet count. Trust the template mapping in the config, not the header names alone.
- **Two identifiers per line**: e.g. a GTIN in the "SKU" column and the real SKU in "Description". Use the configured match field.
- **Pickup orders**: "Customer Pick Up" / "will call" in instructions or ship-via; the ship-to may be the customer's own address.
- **Forms with free text**: quantities written in words or with packaging (e.g. "3 cases of 12"), PO numbers like "verbal". Extract what is clear, put the rest in the comment, and never invent a PO number.

## customer_purchase_order
A purchase order issued *to the merchant* by a buyer: "Purchase Order", "Supplier: <merchant>", buyer terms and conditions. May be for goods or for services (e.g. kitting, labor billed per lot). Often only page 1 matters; the rest is legal terms.

Treat as an order request only if the config says so, and map service lines to the product the merchant names in the config. Use the PO number as the external ID and PO number.

## inbound_receipt
Goods coming **into** the merchant's warehouse, not going out: packing lists ("Shipped To: <merchant's warehouse>"), straight bills of lading consigned to the merchant, "INBOUND" files with PO number, vendor, item, quantity, batch. These are not sales orders.

These still become a record in Zoey (draft, order or quote, per the config) on the account of the customer the document is for, like any other document. Use the document's own number in the name (e.g. "PO10212026"). The ship-to is usually the merchant's own warehouse. Never adjust inventory levels from these unless the config explicitly turns that on, and never from a packing list alone (shipped is not received).

## supporting_document
Safety data sheets, certificates of analysis, labels, photos. Not orders by themselves. If they arrive with an order, note them on the draft ("SDS for <product> attached to the email; instructions say to include it"). If they arrive alone, skip.

## not_an_order
Replies, questions, out-of-office messages, newsletters, invoices from vendors, statements. Skip, or review if it mentions an existing order (e.g. a change request).

## Classification checklist
1. Who is the goods flow going to? Out to a third party = order request. In to the merchant = inbound receipt.
2. Who issued the document? A buyer's PO to the merchant = customer PO. A customer's shipment instruction = order request.
3. Is there at least one line with an identifiable item and quantity? If not, it is not an order.
4. Is it a scan? Render and read it; if any field you need is unreadable, review.
5. When in doubt, review. Say in the summary what made it unclear.
