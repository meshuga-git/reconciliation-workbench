# Reconciliation Workbench 2.1.0

An offline, file-based prototype for reviewing bank payments, open invoices/bills, and Stripe/Shopify Payments settlements. It generates explainable suggestions for human approval. It does not connect to accounts or post anything to the books.

## Start on a PC

1. Download the standalone HTML, or extract this ZIP into a new folder.
2. Open **Reconciliation-Workbench-2.1.0.html** in a desktop browser. If it opens as text, choose **Open with** and your browser.
3. Choose the fictional five-client example. The sidebar contains three QBO and two Xero workspaces. QBO means QuickBooks Online; it is a system label, not a required file extension.
4. Start with the professional-services client. Inspect the evidence for B02: one payment of 1,000 covers explicitly referenced invoices of 600 and 400.
5. Select the Stripe client. Inspect SB01: gross payments of 1,000 less reported fees of 30 explain the 970 deposit; the payment references also link to two open items.
6. Review a suggestion, enter your name and choose acceptance or rejection. Add a note to an exception. These are local review decisions only.
7. Save the workspace JSON, locate the downloaded file and reopen it. Export review and audit CSVs separately.

No Python, Node.js, installer, server, account, internet connection, or API key is needed to open the supplied application. The ZIP reader is bundled locally. Developer test dependencies are separate. Choose English or Polski inside the application.

## Changes in 2.1.0

- **Field-specific column menus.** Each mapping field presents relevant column choices. Unfamiliar headers remain available through an explicit per-field control, and existing mappings remain visible. You still inspect and confirm the interpreted source before applying it.
- **Accounting system selector.** Choose **QuickBooks Online (QBO)** or **Xero**. Older saved workspaces retain their original system value rather than silently changing it.
- **Files tied to each case.** Open **examples/index.html** for the five numbered demonstrations, file download links, exact import settings and expected outcomes. Each case has a real Excel workbook as an open-item alternative, alongside its CSV sources. The optional `.qbo` example is a bank statement.
- **Reconcile this client.** This is the new action label. It generates the same explainable local suggestions for review.

Application release **2.1.0** retains matching engine **2.0.0** and workspace schema **1**. The matching rules have not changed. Keeping the engine version preserves valid approvals and history in saved 2.0 workspaces; changing a source, rule or client scope still invalidates the affected review context visibly.

## Which files belong to which demonstration?

The **Load five-client example** button, `examples/five-client-demo.json`, and the source files in the five case folders contain the same fictional accounting scenarios. The button loads them with their mappings and settings already supplied. Importing the individual files lets you test the file-selection and mapping workflow yourself.

| Case | Folder | Bank rows | Suggestions before review | Exceptions |
| --- | --- | ---: | ---: | ---: |
| 1. QBO — Professional services | `examples/qbo-services/` | 7 | 2 | 5 |
| 2. QBO — Stripe settlements | `examples/qbo-stripe/` | 4 | 2 | 2 |
| 3. QBO — Shopify settlements | `examples/qbo-shopify/` | 2 | 1 | 1 |
| 4. Xero — Supplier payments | `examples/xero-suppliers/` | 4 | 2 | 2 |
| 5. Xero — Review exceptions | `examples/xero-services/` | 4 | 1 | 3 |
| **Total** | **3 QBO + 2 Xero** | **21** | **8** | **13** |

All 21 bank rows remain unresolved until review: eight have eligible suggestions, and 13 are exceptions. The guide explains each row, including intentional failures. An exception in these examples is often the expected result.

Open `examples/index.html` in your browser for the step-by-step workflow, or read `docs/EXAMPLE-FILES.md`. The examples use genuine CSV, XLSX and OFX/Web Connect file structures with fictional data. They are not exports obtained from live provider accounts, and enriched fields are identified explicitly. A genuine file format alone does not establish compatibility with every QBO/Xero/processor export.

## What the prototype demonstrates

- Exact one-to-one matching using a unique reference, currency, selected money direction, remaining balance, and any enabled date/party checks.
- A payment covering multiple whole invoices when the payment explicitly names them using the selected separator. It does not search arbitrary combinations whose amounts happen to add up.
- Processor payout reconstruction: signed gross minus reported fees equals net on each component; signed component nets explain the batch and the bank deposit. Optional summaries and component counts provide additional checks.
- Optional explicit links from positive sale/payment components to remaining open invoice balances. Settlement-only approval leaves the invoice inventory unresolved.
- Per-client exceptions, reviewer notes, local approval history, rule/version evidence, source record provenance, and JSON save/reopen.

No fee is inferred from a difference. Unknown transaction types, missing detail, ambiguous references, mismatched totals, mixed currencies and conflicting allocations remain explained exceptions. A recognized adjustment can explain settlement arithmetic without determining its expense, credit-note, tax or other accounting treatment.

## Inputs and their meaning

Use one bank-account scope per client workspace. Add separate workspaces when a client has more than one independent account scope. This release permits up to 20 workspaces within the aggregate saved-file budget.

| Source | Expected evidence |
| --- | --- |
| Bank | A selected CSV, XLSX or supported OFX/.qbo statement with amount, currency, reference, ID and selected dates/party. |
| QBO/Xero open items | A selected report/export with remaining unpaid balances. An invoice line amount or original total is not an inferred outstanding balance. |
| Stripe/Shopify payout transactions | Explicit payout identity, type, signed gross/fee/net, currency, and selected payout dates. Optional item references enable invoice linking. |
| Optional payout summary | Verified payout identity, amount and currency; optional reference, status and component count. |

The profiles suggest mappings for documented field names; they do not prove a file came from a provider. Confirm the selected columns and the interpreted preview. Missing required information blocks useful matching instead of being fabricated.

CSV and XLSX inputs use explicit decimal/grouping conventions and dates. For Excel reports choose the worksheet and header/data range. The five fictional open-items workbooks use sheet **Open items**, header row **4**, and **Excel 1900** date interpretation. Formula cells use only supplied cached values, with warnings; formulas/macros are not executed. Old binary XLS, PDF and QIF are not supported in this release.

OFX/.qbo is a bank-statement option. It is not a QBO company file or an open-invoice export. The restricted reader rejects unsupported or malformed statements instead of guessing account ownership. Keep original files: the saved workspace preserves selected values, mappings and provenance, not the original Excel binary.

## Do not infer a missing balance or payout ID

A Xero invoice export may have several rows per invoice and may lack the remaining balance needed here. Obtain a suitable open-balance report or an explicitly verified enriched file. The repeated-balance mode collapses repeated IDs only when their mapped remaining balance and identity fields agree, preserving the contributing row numbers. It does not add those repeated balances or derive them from UnitAmount.

A Shopify payout-list export may lack the payout ID needed to join transaction details. Transaction details alone can support a complete declared settlement batch. If a summary is supplied, its join identity must be explicit. Do not manufacture one from amount/date.

The demo's Xero balance fields, Shopify summary IDs/counts, Stripe summary layout and sales-to-item metadata are explicitly supplied fictional evidence. They are not claims that every native export includes those columns. Real client exports and accountant acceptance have not been supplied or verified.

## Use your own files

1. Add a client/account and identify its scope and period. Choose **QuickBooks Online (QBO)** or **Xero** from the accounting-system selector.
2. Add a source and choose its accounting role. Choose CSV, XLSX or the restricted bank-statement reader explicitly. For text files select encoding and separator; for spreadsheets select sheet/header/range.
3. Read the file, inspect its actual headers, and map the fields. Choose decimal/thousands conventions, currency source, date interpretation, and the repeated-balance mode if applicable. Check the preview and confirm the selected snapshot's completeness.
4. Stage the source. Repeat for open items and any processor detail/summary files. Replacing a source replaces its entire slot; it never silently appends another export.
5. Choose money direction, sign convention, decimal precision, reference/name comparison, date checks, grouping separator and payout evidence requirements. The permitted component types and settled status values must match the inspected source and your intended policy.
6. Confirm the rules and select **Reconcile this client**. Inspect each suggestion's evidence before accepting or rejecting it. Exceptions allow reviewer notes. Rejected suggestions and noted exceptions remain unresolved.
7. Save JSON and verify the downloaded file. Keep the original source files and previous workspace versions. Export the current client's review CSV and audit CSV when needed.

The selected dates are calendar dates as written in the files. There is no implicit timezone conversion. Select comparable payout/effective dates rather than mixing charge creation dates with settlement dates. One precision choice applies within each client/account scope; currencies never match across codes and no conversion occurs.

## Safe changes and saved work

File reading, source mapping and rule editing are staged. Pending changes hide stale results and block exports/reviews. Discarding changes restores the valid committed workspace. A complete workspace is validated and checked against its byte budget before a state change is adopted. Invalid files, failed reviews and oversized next states leave the prior workspace intact.

Changing a client's inputs or rules clears that client's current decisions and comparison/review history after a visible confirmation. The workspace records the invalidation counts; other clients remain unchanged. The application does not archive complete previous input contexts inside the new workspace. **Preserve earlier saved JSON versions for historical evidence.** Rerunning an unchanged context retains its valid decisions. Reopening recomputes the evidence and removes decisions/history that no longer agree with it.

A browser download request does not prove a file reached disk. The application keeps a warning until you acknowledge possession of the JSON or reopen a saved workspace. There is no automatic storage, autosave or crash recovery. Reviewer names and timestamps are local declarations; the editable JSON is not an authenticated, tamper-proof, shared accounting audit system.

## Capacity

| Limit | Enforced boundary |
| --- | --- |
| Client/account scopes | 20 per workspace |
| Source slots | 6 per scope: bank, open items, and one summary + one detail source per processor |
| Each input file | 2 MiB |
| Each selected source table | 2 MiB, including saved metadata/provenance |
| Data records per source | 5,000 |
| Columns / cell length | 100 columns / 10,000 UTF-16 text units |
| Explicit invoice group | 2–50 references |
| Saved workspace | 16 MiB of complete UTF-8 JSON |
| Each review/audit CSV | A separate 16 MiB limit; no partial export |
| History / reviewer / note | 10,000 events per client, 200 / 4,000 text units; aggregate workspace limit still applies |
| Visible records | 100 per page; saved data and reports contain all records within their own limits |
| XLSX archive | 1,000 ZIP entries, 16 MiB aggregate expanded bytes, 200,000 XML element starts per part, 100,000 populated selected-sheet cells |

CSV/XLSX selection reads a bounded source of up to 6,001 rows, including headings; the selected data must remain within 5,000 records. Limits are not additive capacity promises: source text, metadata, rule contexts, review history and JSON escaping all consume the total budget. A project that can be saved can still exceed a report's independent budget. Split large scopes or shorten input columns explicitly; the application never truncates accounting records to create an apparently successful result.

## Existing Core 1.0.1 projects

Workbench uses a new, explicit project format. Earlier approvals are not silently converted. The ZIP includes `legacy/Polish-Reconciliation-Core-1.0.1.html`; use it to open earlier `reconciliation-core` JSON files. Keep the old JSON with that application. Start a new Workbench workspace with confirmed input interpretations for the expanded relationships.

## Developer files

- `src/`: import, matching/state, UI and fictional-demo modules.
- `build.py`: reproducible standalone-HTML assembly, using only Python's standard library.
- `vendor/`: local ZIP reader and license notices.
- `examples/`: fictional sources, expected outcomes, XLSX and optional OFX fixtures.
- `docs/`: rules, support boundaries, architecture and verification evidence.
- `tests/`: engine/import/integration/DOM regression suites and pinned developer dependencies.

To rebuild: `python build.py`. To run developer tests: `cd tests`, `npm ci --ignore-scripts`, then `npm test`. These tools are not required by the end user. DOM tests execute the actual assembled HTML under jsdom. They do not certify native browser layout/download dialogs, Excel behavior, real exports, accountant approval, or API access.

See `docs/RULES-AND-EXCEPTIONS.md`, `docs/IMPORT-SUPPORT.md`, `docs/ARCHITECTURE.md`, and `docs/VERIFICATION.md` for the detailed scope and measured evidence.

For the complete reproducible release check, run `python tests/verify-release.py` from the package root after installing the pinned test dependencies. It rebuilds and verifies the actual HTML, runs all regression families and capacity fixtures, and writes TAP/JUnit results plus exact source/build hashes into `docs/testing/`.
