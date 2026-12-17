# Guided setup

Setup is a step-by-step conversation that takes a merchant from nothing to a scheduled, monitored import. Run it when someone asks to set up email order import, or when the rulebook doesn't exist yet. It works for any Zoey store and any kind of business: never assume the merchant's industry, document types or column names. Learn them from their answers and their sample files.

## How to run it

- **One step at a time, in order.** Start each step with a one-line header so the merchant always knows where they are, e.g. **Step 4 of 10 – Review sample files**. Finish a step (its "Done when" is true) before starting the next. If the merchant wants to stop, tell them which step they're on; they can resume later by asking to "continue order import setup".
- **Look before you ask.** Before each question, find what you can yourself through the email connector and the Zoey MCP (accounts, attributes, roles, payment and shipping methods, catalog matches, sample emails), then ask the merchant to confirm or correct it. Don't make them type what you can look up.
- **Few questions at a time.** Two to four per message. Use multiple-choice questions when the tool exists, put the recommended option first and mark it "(Recommended)". Free text is always allowed.
- **Explain in business terms.** No endpoint names or JSON in what the merchant sees.
- **Record every answer in the rulebook as you go** (`config-template.md`), including use-case-specific rules in plain language under `custom_rules`. Show the merchant what you recorded at the end of each step in two or three lines.
- **Nothing is written to their store until Step 6**, and then only in test mode first.
- Never ask for passwords, API keys or tokens in chat. Connectors handle sign-in.

---

## Step 1 of 10 – Connect the email account

**Goal:** Claude can read the inbox where orders arrive and can label/move emails there.

1. Ask which mailbox receives orders and which provider it uses (Google Workspace / Gmail, Microsoft 365 / Outlook, or other).
2. Check whether that provider's connector is connected. If not, guide them to connect it in Claude's connector settings and sign in with the account that has access to the order mailbox. If the order mailbox is a shared mailbox, confirm the signed-in account can open it.
3. Test it: list the 5 most recent emails in that mailbox (sender, subject, date, attachment names) and ask the merchant to confirm it's the right inbox.
4. Confirm Claude can create and apply labels/folders/categories there (create the markers in Step 3, not yet).

If their provider has no connector, say so, and suggest forwarding order emails automatically to a mailbox on a supported provider.

**Done when:** Claude has listed recent emails from the correct mailbox and the merchant confirmed it.

## Step 2 of 10 – Connect the Zoey store

**Goal:** Claude is connected to the right store, signed in as the right Zoey admin user.

1. If the Zoey tools are already available, run the health check and confirm the store with the merchant. If more than one Zoey store is connected, ask which one.
2. Otherwise, walk them through it:
   1. **Choose the admin user.** The connection can do whatever that admin user's role allows. Recommend creating a dedicated admin user (e.g. "Claude Order Import") with a role limited to what the import needs: drafts/orders/quotes, customers and accounts read (plus write if contacts will be added), catalog read. This also makes everything the import does easy to trace.
   2. The connector address is the store's own address followed by `/mcp`, for example `https://www.yourstore.com/mcp`. The exact address is shown under **Connector URL** in the Zoey admin at **Settings › MCP Server**. If that page says AI apps can't connect, set **Allow AI apps to connect** to **Yes** and click **Save Settings**.
   3. In Claude, add a **custom connector** and enter that whole address. It is Zoey's MCP server for their own store; its tools are listed in this plugin's README under "Your store's Zoey connector". (On Team/Enterprise plans an Owner may need to add the connector for the organization first.)
   4. Claude opens the Zoey login: sign in **as the user from step 1**, review the request, click **Authorize**.
   5. If the Zoey tools don't appear in this chat, start a new chat and say "continue order import setup". Nothing has been saved to the store yet.
3. Test it: read the store's health check and list a few company accounts, and ask the merchant to confirm it's the right store.

**Done when:** Claude can read from the correct store, connected as the intended admin user.

## Step 3 of 10 – Basic questions

**Goal:** the shape of the import, before looking at files.

Inbox
1. Does this inbox receive only orders, or also questions, replies, invoices, notifications or newsletters? If mixed, is there a sender list, subject pattern or forwarding rule that reliably marks order emails?
2. How should handled emails be marked? Recommend three labels/folders: `Zoey Import/Done`, `Zoey Import/Needs Review`, `Zoey Import/Skipped` (create them now). Should handled emails stay in the inbox or be moved?
3. Should the first run only look at emails received from go-live onward? (Recommended.) Or also a backlog, and from what date?

What gets created
4. What should the import create in Zoey: **drafts** for staff to review, **orders**, **quotes**, or a mix depending on the kind of email? (Recommend: drafts only for the first few weeks.)
5. Who identifies the customer? Usually one of: the sender's email address, the sender's company domain, or a customer/company name or account number written inside the document. Can a third party (a broker, a customer's logistics team, a forwarding address) send on a customer's behalf?

Review and tracking
6. Who reviews what the import creates, and where do they look? (Drafts list, order grid filtered by source, the run summary.)
7. Should imported drafts be **private** (hidden from the customer on the storefront) or **visible** to the customer? (Recommend private.)
8. **Source tag.** Recommend an order attribute that marks every imported record (e.g. Order Source = "Email import (Claude)"). List existing attributes and suggest one, or ask them to create one. Should the document's own order/PO number also go into its own attribute for searching and duplicate checks?

**Done when:** the inbox markers exist, and record type, customer identification, reviewers, visibility and tracking are recorded.

## Step 4 of 10 – Review sample files

**Goal:** learn what their emails actually look like.

1. Get samples: offer to pull the last 1–2 weeks from the inbox (recommended), or have them attach 5–10 emails. Ask for the messy ones too: scans, unusual layouts, partial orders, emails that confused staff.
2. Read every email and attachment (CSV/Excel as text so leading zeros survive; scanned PDFs read visually). Then show a table grouping them into **kinds of email**: for each kind, the count, an example file name, what it appears to be (e.g. "ship-out request in a fixed CSV template", "scanned order form", "purchase order addressed to you", "packing list for goods arriving", "safety data sheet", "reply/question"), and what you propose it should become (draft / order / quote / skip / review).
3. For each kind, ask the merchant to confirm or correct what it is and what it should become. Ask about kinds that are common in other businesses but missing from the samples only if relevant.
4. For each **fixed layout** (same columns every time): show the column mapping you inferred (order number, customer, date, ship-to fields, item/SKU, description, quantity, unit, lot/batch, ship via, instructions, price) and ask them to confirm. Point out anything odd you saw, for example:
   - a column whose name doesn't match its contents
   - two identifiers per line (e.g. a barcode in the SKU column and the real SKU elsewhere)
   - the same item repeated on several rows (e.g. one row per lot)
   - several orders in one file
   - values that need care (leading zeros, dates, trailing spaces)
5. Test matching on real data: look up 5–10 sample lines in the catalog and 3–5 sample customers in the accounts, and show what matched and what didn't.

**Done when:** every kind of email in the samples has an agreed outcome, and every fixed layout has a confirmed column mapping.

## Step 5 of 10 – Advanced questions

**Goal:** the detailed rules. Ask only the ones relevant to what the samples showed.

Customers and contacts
1. **Name mapping.** Show names found in the samples next to the Zoey account you'd match them to, and ask them to confirm or correct each one. Include spelling variants of the same customer.
2. **Domain mapping** (optional): email domains that always mean a particular account. Never map shared domains like gmail.com or outlook.com.
3. **Unknown senders.** When the customer is clear from the document but the sender isn't a contact on that account: flag for review, propose "add sender to account" in the run summary for someone to approve (recommended to start), or add them automatically.
4. If adding automatically: which **account role** should new contacts get (list the non-main roles), which customer group, and should they receive the **welcome email**? (Default **no**, so nobody gets an unexpected email.)
5. When no account can be identified: review only. (Never create new accounts.) Confirm.

Products and quantities
6. Which field holds the Zoey SKU for each layout? If customers use their own part numbers, is there a cross-reference (a product attribute, a spreadsheet)?
7. Units: does the document's quantity mean the same unit as the Zoey product (each, case, pallet, drum)? Any conversions?
8. Repeated rows for the same item: combine into one line with the total quantity, keeping per-row details (e.g. lot/batch numbers) in the comments? (Recommended.) Note: Zoey records lot numbers on shipments, so they're kept in the comments for whoever ships.
9. Lines to ignore (pallets, freight lines, notes, totals)?
10. A line that doesn't match a product: leave it off and note it (recommended when at least one line matched), or send the whole email to review?

Price, shipping, payment
11. Price: use Zoey's price for the account (recommended), the price in the document when there is one, or a fixed amount (e.g. $0 or a service fee)? What if the document price differs from Zoey's?
12. Ship-to addresses not saved on the account: put them on the order only (recommended), save them to the account, or review?
13. Map the document's "ship via" values to Zoey shipping methods (list the store's methods). What counts as a pickup?
14. Payment method for imported records, and where the PO number comes from (a PO field, the document's order number, or none). Never invent a PO number when the document has none or says something like "verbal".
15. Sales rep assignment, if any.

Quotes (only if any kind of email becomes a quote)
16. Which **quote status** should imported quotes get? List the store's statuses. Should they stay unsubmitted for staff to send? (Recommended.)

Attachments, comments and required fields
17. Attach the files each record was built from to the draft/quote/order so staff can see the source in Zoey? Only the source documents (recommended), or every attachment? Also the whole email as an .eml file? Files over about 7 MB will be noted instead of attached.
18. Add the email's sender, date, subject and body to the record's comments? (Recommended.)
19. List the store's required draft/order attributes, required quote attributes, and required customer and account attributes. For each one the email won't supply, what default value should be used?

Draft or automatic
20. If they want automatic orders now or later: which rules must all pass? Offer: known contact on exactly one account; this kind of email is on the automatic list; every line matched exactly; no document price, or it matches Zoey's; ship-to matches a saved address; total under a limit; PO number present; not a duplicate of an existing record; no special instructions that need a person. Should customers get the normal new-order email for automatic orders? (Recommend no.)
21. Replies on a thread that already created a record (e.g. "please add 2 more"): send to review (recommended) or update the existing draft?
22. Duplicates: if the same document arrives twice, skip it and note it (recommended)?

**Done when:** every relevant question has an answer recorded, and you've shown the merchant a short plain-language summary of their rules.

## Step 6 of 10 – Run tests

**Goal:** prove it works on their real emails before anything is automatic.

1. **Dry run.** Process the sample emails (or the last few days) without writing anything to Zoey or marking emails. Show one row per email: kind of email, account matched, what would be created (draft/order/quote), lines matched (e.g. 4 of 4), ship-to, and notes (assumptions, skipped lines, anything for review).
2. **Live test.** With the merchant's OK, process 2–3 emails for real, as drafts only (or quotes, if that's the use case), with attachments and comments. Give them the record numbers and ask them to open each one in the Zoey admin and check customer, lines, quantities, ship-to, attachments and comments.

**Done when:** the merchant has checked the dry run and the live test records.

## Step 7 of 10 – Confirm or revise the logic

**Goal:** a rulebook the merchant agrees with.

1. Ask what was wrong or surprising in the tests. Turn each correction into a rule in plain language, add it to the rulebook, and repeat the dry run on the affected emails to show the fix.
2. Show the final rulebook as a readable summary (not raw config): what each kind of email becomes, how customers and products are matched, defaults, what goes to review.
3. **Save the rulebook** where every scheduled run can read it. Recommended: inside the scheduled task's prompt (Step 8), which every run reads. If the merchant also uses Claude's memory, a copy can be saved there for setup conversations, but the scheduled task's copy is the one runs follow; say so, so there's one source of truth.
4. Delete or keep the test records? Ask; deleting is their call, done by them in Zoey.

**Done when:** the merchant approves the rulebook and it is saved.

## Step 8 of 10 – Schedule the job

**Goal:** the import runs on a schedule.

1. How often? Hourly during business hours, every few hours, or once or twice a day. (Scheduled tasks run at most hourly.) Which time zone and days?
2. Maximum emails per run (recommend 25; more wait for the next run).
3. Create the scheduled task with the prompt in `scheduled-task-prompt.md` and the approved rulebook pasted in.
4. Run it once now and check the result together. When Claude asks for permission to use a tool, allow only the tools in the plugin README's "Permissions the import uses" list, and only for this task. Decline any other tool. If a later run stops to ask about a tool on that list, approving it then is fine.

**Done when:** the scheduled task exists, has run once successfully, and the merchant saw the result.

## Step 9 of 10 – Error handling and notifications

**Goal:** the right people hear about problems quickly.

1. **Run summary:** where should it go (email address, Slack/Teams channel, nowhere)? Should runs with nothing new post anything? (Recommend: silent when empty, plus one daily "still running" message.)
2. **Needs-review alerts:** who should be told when an email goes to review, and how quickly? (Every run, or a daily digest?)
3. **Failures:** who is notified if a connector is disconnected or its sign-in expires, Zoey returns errors, or a run can't finish? (Name a person and a backup.)
4. **Retries:** an email that fails because of a temporary error (connector timeout, Zoey error) gets a `Zoey Import/Retry` label and is tried again on the next run; if it fails again it moves to Needs Review with the error. Confirm.
5. **Pause switch:** tell them how to pause (pause or turn off the scheduled task) and that turning it back on picks up where it left off.

**Done when:** destinations and contacts for summaries, reviews and failures are recorded in the rulebook and the scheduled task.

## Step 10 of 10 – How to keep improving it

Tell the merchant, in plain language:

1. **New edge cases go to Needs Review**, never guessed. Each one appears in the run summary with the reason and, where possible, a suggested rule (e.g. "Add 'ACME Logistics' as a name for account Acme Corp?").
2. **To teach it a new rule,** open Claude and say "update the order import rules", then describe the case or forward/attach the email. Claude will propose the rule in plain language, dry-run it on that email, and once approved, update the rulebook in the scheduled task and add a dated entry to the rulebook's change log.
3. **To re-run an email** after a rule change, move it back out of Needs Review (remove the label) and it's picked up on the next run.
4. **Monthly check-in (recommended):** ask Claude to "review the order import" to get a summary of what went to review and why, with suggested rules for the most common reasons.
5. **New sender, new layout, new kind of email:** send a sample through "update the order import rules" before it becomes routine.
6. **Updates from Zoey:** the skill updates automatically when Zoey publishes a new version; their rulebook is kept and not overwritten.

**Done when:** the merchant knows how to add a rule, re-run an email and pause the job. Setup is complete.
