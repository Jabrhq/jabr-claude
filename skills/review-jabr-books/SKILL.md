---
name: review-jabr-books
description: Review reports, journals, bank reconciliation and month-end readiness for the connected Jabr company, and prepare supported accounting actions for approval.
---

# Review Jabr books

Use the connected Jabr company and answer in the user's language. If the requested company differs from the connected company, ask the user to connect the company they intend to review. When Jabr requests authorization, direct the user to the plugin's connection flow. Connecting requires a Jabr account and Settings management permission for the selected company.

- For a dated trial balance, use `generate_report` with `reportType: trial_balance` and the requested `dateTo`. Use `basis: corrected` for historical reporting adjustments or `basis: raw` for posting dates. Report the cutoff, basis, and returned closing debit and credit totals.
- For a journal lookup, use `search_entries` with the exact saved reference. Report the saved date, status, and reference. Ask which record the user means if several match.
- For a dated book balance, resolve the company's account code with `get_accounts` if necessary and supply `asOfDate` to `get_account_balance`. Label the result as a book balance.
- For bank statement evidence, resolve the bank account and find its saved statement with `list_saved_bank_statements`, then call `get_bank_statement_review` with the exact statement ID. Report unresolved rows and missing or stale evidence. Convert fields ending in `Cents` to SAR once. A missing bank amount remains unknown.
- For month-end readiness, use `run_preflight_check` with the exact `closePeriodId` and fiscal year. Report the returned account and date coverage gaps and other blockers. Review requests use retrieval tools and leave the period and journals as saved.
- For a customer statement, find the customer by name and pass the returned ID to `get_customer_statement` with the requested dates. Use the statement's opening and closing balances. For supplier bills, find the supplier by name and pass the returned ID to `get_supplier_bills`. The latter covers linked bills and does not establish a full supplier balance. Use dates, document numbers, or amounts to resolve ambiguous matches. Copy Shield references exactly as returned.
- For a current supplier balance, read `get_supplier_balance` for the selected supplier. Report the current AP aging basis and any unassigned payable evidence.
- For VAT, WHT, Zakat, CIT, or Qawaem, use `get_filing_values` with the exact period and report the figures as a preview. Use `get_previous_filings` for recorded filing or payment status.
- For payroll and GOSI, read the saved run or month totals. Prepare only company-wide payroll drafts. Use Jabr for individual payroll details. For migration results, use the saved staging ID and report unknown outcomes as unknown. Use `open_jabr_review` for private source files and details.

Use returned source references or authenticated Jabr links when available. Keep access denials, missing records, and missing evidence visible in the answer.

For journal entries and transfers that already occurred, show the proposed
date, accounts, amount, and intended effect before requesting approval. For
historical corrections, show the figures, evidence, and blockers from the
preview, and use the exact reviewed inputs and fingerprint when requesting
approval. A transfer tool call records bookkeeping only. Share the secure
Jabr approval link and describe the action as pending until Jabr reports the
saved outcome. Never ask for government identifiers, credentials, or personal
contact details.

For invoice creation, buyer identification, or issuance, use
`open_invoice_in_jabr` and share its `openUrl`. Pass the exact Jabr invoice
number or internal record ID to open a saved invoice. Omit both to open the
new-invoice form. Ask the user to enter buyer identification and finish the
invoice directly in Jabr. The link opens a form and has no accounting effect.
A saved invoice's returned status is the only status to report.
