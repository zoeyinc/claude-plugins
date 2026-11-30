# Rulebook template

The merchant's rulebook (also called the config). The guided setup fills this in and Improve mode updates it. Keep it in plain YAML-style text so it can be pasted into the scheduled task prompt or saved as `config.md` in the skill folder. Anything left blank uses the default shown.

```yaml
version: 1
store: ""                         # Zoey store URL (the store the Zoey connector is signed in to)
dry_run: true                     # true until the merchant approves go-live

inbox:
  provider: ""                    # gmail | outlook | other
  mailbox: ""                     # address or folder Claude reads
  order_email_filter: ""          # optional: sender list / subject pattern that marks order emails
  lookback: "since go-live"       # first run only; later runs use the markers
  max_per_run: 25
  markers:
    done: "Zoey Import/Done"
    needs_review: "Zoey Import/Needs Review"
    skipped: "Zoey Import/Skipped"
    retry: "Zoey Import/Retry"
  archive_after_processing: false
  thread_replies: review          # review | update_draft

tracking:
  draft_visibility: private       # private (is_private 1, hidden on storefront) | visible
  attach_files: source_documents  # source_documents (files the record was built from) | all_attachments | none
  attach_eml: false               # also attach the whole email as .eml
  email_in_comments: true         # add the email's sender, date, subject and body to the comments
  source_attribute: { code: "", value: "Email import (Claude)" }   # order attribute for every import
  external_id_attribute: ""       # optional order attribute for the document's order/PO number
  draft_name_format: "Email {external_id} – {account}"
  admin_user: ""                  # the Zoey admin user the MCP is connected as (for reference)

document_types:                   # one entry per type found in setup; action = draft | order_if_criteria | quote | skip | review
  - type: outbound_order_request
    action: draft
    template: ""                  # optional name of a fixed template below
  - type: customer_purchase_order
    action: draft                 # or quote
  - type: inbound_receipt         # packing lists, BOLs, inbound PO files, ASNs
    action: draft                 # still recorded in Zoey, labelled as inbound
    label: "INBOUND"
  - type: supporting_document     # SDS, certificates, labels
    action: note_on_draft
  - type: not_an_order
    action: skip

templates:                        # fixed column layouts some senders use
  - name: ""
    match: ""                     # how to recognise it, e.g. header row starts with "OrderID,Customer,External ID"
    columns:
      order_id: ""
      customer_name: ""
      order_date: ""
      ship_to: { name: "", address1: "", address2: "", city: "", region: "", postcode: "", country: "", phone: "" }
      sku: ""
      description: ""
      qty: ""
      uom: ""
      batch: ""
      ship_via: ""
      instructions: ""

customer_identification:
  order: [sender_contact, sender_domain, document_name]
  domain_map: {}                  # "example.com": "<Zoey account name or ID>"
  name_map: {}                    # "Name as it appears in documents": "<Zoey account name or ID>"
  sender_is_always_customer: false
  unknown_sender_policy: propose  # review | propose | auto-add
  new_contact_group_id: ""        # for auto-add
  send_invite_to_new_contacts: false   # default false -> zoey_customer_confirmation 1 (no email); true -> 2
  new_contact_role_id: ""         # non-main role from accounts_roles_get_all
  new_contact_required_attributes: {}  # defaults for required customer attributes
  create_accounts: false          # strongly recommended false

products:
  match_field: sku                # sku | item_number | upc | description
  lookup_order: [sku_exact, attribute]
  alt_attribute: ""               # e.g. a UPC or customer part number attribute
  cross_reference: ""             # where customer part numbers are mapped, if anywhere
  combine_repeated_skus: true
  uom_conversions: {}             # "CS": 1, "EA": 0.0417 ...
  ignore_lines_matching: []       # e.g. ["PALLET", "FREIGHT"]
  unmatched_line: note_on_draft   # note_on_draft | review_whole_email

pricing:
  source: zoey                    # zoey | document
  flag_difference_over_pct: 0

shipping:
  ship_to_unmatched: one_off      # one_off | save_to_account | review
  default_method: ""
  ship_via_map: {}                # "LTL": "<zoey method code>", "Customer Pick Up": "<method>"
  pickup_keywords: ["customer pick up", "will call", "pickup"]

payment:
  method: ""                      # e.g. purchaseorder
  po_number_source: document      # document | order_id
  sales_rep_user_ids: []
  required_attributes: {}

quote:
  status: ""                      # status to set on imported quotes, e.g. "Quote Pending"
  submit: false                   # never submit/convert unless explicitly true

required_attributes:              # defaults for required draft/order/quote and account attributes
  order: {}
  quote: {}

auto_order:
  enabled: false
  criteria: []                    # from the setup list; ALL must pass
  notify_customer: false

schedule:
  frequency: ""                   # e.g. hourly 7am-6pm Mon-Fri
  time_zone: ""

notifications:
  summary: ""                     # email:address | slack:#channel | teams:channel | none
  empty_runs: daily_heartbeat     # silent | one_line | daily_heartbeat
  review_alerts: ""               # where needs-review items go if different from summary; or "daily_digest"
  failures: ""                    # person/channel told about disconnected connectors and failed runs
  failures_backup: ""

custom_rules: []                  # plain-language, merchant-specific rules added in setup and Improve mode
#  - "Emails from orders@example.com are always for account Example Co."

change_log: []                    # one entry per rule change
#  - date: 2026-12-01
#    change: "Added name mapping 'Example Logistics' -> Example Co."
#    reason: "Email 'PO 4410' from logistics@example.com went to review"
#    approved_by: "Jane (ops)"
```
