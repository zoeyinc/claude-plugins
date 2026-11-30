# Improving the import

The rulebook is meant to grow. Every email the import couldn't handle confidently goes to Needs Review instead of being guessed, and each of those is a chance to add a rule.

## Improve mode ("update the order import rules")

1. **Understand the case.** Ask the merchant what should have happened, or read the email they forwarded/attached or the Needs Review item they point to. If the run summary already suggested a rule, start from that.
2. **Propose the rule in plain language**, scoped as narrowly as the case needs. Examples:
   - "Emails from orders@northwind.example are always for account Northwind Supply."
   - "In the 'Weekly Release' spreadsheet, the item number is in column D, not the SKU column."
   - "'FedEx Freight Economy' means shipping method LTL."
   - "Lines with description starting 'PALLET' are ignored."
   - "Purchase orders for services become quotes with status Quote Pending."
   Say which part of the rulebook it changes. If it would contradict an existing rule, show both and ask which wins.
3. **Test it.** Dry-run the affected email(s) with the new rule and show the result. If it touches matching logic used by other senders, also dry-run 2–3 recent emails that previously worked, to make sure they still do.
4. **Save it** once the merchant approves:
   - update the rulebook in the scheduled task's prompt (and in any other copy the merchant keeps, e.g. memory), and
   - add an entry to the rulebook's `change_log`: date, what changed, why (the example email's subject/sender), and who approved it.
   If you can't edit the scheduled task from here, give the merchant the updated rulebook and tell them exactly where to paste it.
5. **Re-run the email:** tell the merchant to remove the Needs Review marker from it, or offer to process it now.

Never add a rule that breaks a hard rule in SKILL.md (e.g. "submit orders without review for everyone", "email the customer", "delete duplicates"). Explain why and offer the closest safe alternative.

## Review mode ("review the order import")

1. Look back over a period (default: the last 30 days) using the inbox markers and the source tag on Zoey records.
2. Report:
   - totals by result (drafts, orders, quotes, needs review, skipped, failed)
   - the most common reasons for Needs Review, with a suggested rule for each
   - senders or layouts seen for the first time
   - records staff changed a lot after import, if that can be seen (e.g. lines added/removed)
   - connector failures or retries
3. Offer to turn the top suggestions into rules through Improve mode, one at a time.
4. If automatic orders are off and the import has run cleanly for several weeks, ask whether they'd like to turn them on for the most reliable kinds of email (setup Step 5, question 20).
