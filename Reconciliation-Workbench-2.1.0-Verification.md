# Reconciliation Workbench 2.1.0 — verification report

Report date: **27 December 2026**, Asia/Jerusalem.

## Release outcome

All four requested revisions are implemented: field-specific mapping menus, a QBO/Xero accounting-system selector, example files explicitly tied to the five cases, and the **Reconcile this client** action label. The application remains a self-contained offline demonstration of suggestions, exceptions and local review. It makes no API connection or accounting write.

The release contains the standalone HTML, complete source and build tooling, an offline clickable example guide, 20 input-file examples, five single-case workspaces, the combined demonstration workspace, staff guides and test evidence. End users need only a desktop browser; no Node.js, Python, server, account or installation is required.

## 1. Field-specific menus

In **Fictional QBO · Professional services**, the bank-source menus now begin with these relevant columns:

| Workbench field | Normal source-column choice |
| --- | --- |
| Record ID | Transaction ID |
| Date | Date |
| Signed amount | Amount |
| Currency | Currency |
| Whole reference | Reference |
| Customer/vendor | Name |

The same logic applies to the other source roles: remaining balances are distinct from line-item prices; processor gross, fee and net have separate choices; payout IDs, transaction types, statuses and component counts each have their own candidates. The menu filter uses header meaning, without guessing from numeric cell values. Each field has its own **Show all columns** control for an unfamiliar layout.

Filtering or expanding a menu does not choose a different mapping. A previously selected unfamiliar column remains visible and is identified as the current selection. Changes to actual mappings still require confirmation. Automated UI checks cover narrowing, translation, staging, reconciliation, save/reopen and preservation of an explicitly selected unfamiliar column.

## 2. Accounting system and terminology

**Accounting system** is now a selector with **QuickBooks Online (QBO)** and **Xero**, plus an initially blank choice. Stored values remain `QBO` and `Xero`. An older custom system label is retained as a marked saved-value option; it is not silently converted or discarded.

The main action is **Reconcile this client**, with the Polish translation **Uzgodnij dane klienta**. Workflow messages and instructions are updated. Running it generates local suggestions; it does not accept them automatically. Existing internal history action names and report columns remain unchanged for compatibility.

Application release **2.1.0** retains matching engine **2.0.0** and workspace schema **1**. The matching engine, legacy utility module, built-in demo records, combined example JSON and independent expected-result baseline were checked byte-for-byte against the uploaded 2.0.0 package and remain unchanged. Keeping the engine version preserves existing review bindings. The UI regression suite verifies that valid approved workspaces and custom system labels remain intact. Explicit changes to sources, rules or client scope continue to invalidate the affected review context visibly.

## 3. Example files and case traceability

Open **examples/index.html** after extracting the ZIP. It provides the exact source files, source roles, mappings, reader settings, client rules and expected result for every one of the 21 bank rows. `docs/EXAMPLE-FILES.md` provides the same details as a text reference. `examples/CASE-MANIFEST.json` provides the file-to-case mapping in machine-readable form.

The **Load five-client example** button, combined workspace JSON and supplied source files represent the same five fictional accounting cases. The example folders do not introduce additional unrelated scenarios.

| Input format | Files | Contents and use |
| --- | ---: | --- |
| CSV | 14 | Bank rows, open balances, Stripe and Shopify payout summaries/components. |
| XLSX | 5 | One genuine open-items workbook per case; worksheet 1, Open items, header row 4, Excel 1900 dates. |
| OFX / Web Connect `.qbo` | 1 | Optional bank-statement alternative for QBO professional services. |
| **Total evidence files** | **20** | Each has an explicit source slot and documented interpretation. |

The five additional single-case JSON files open one case at a time. They begin as drafts: confirm the rules and select **Reconcile this client** to generate results. They are saved Workbench workspaces, not accounting-system API responses. Use either a CSV or its XLSX alternative for an open-item source; they replace the same source slot.

All 20 file variants were read through the application importer using the documented settings. Normalized accounting facts were compared with the corresponding built-in records. Mixed-format imports reproduced the full expected row outcomes and invoice allocations. The guide's local file and section links were also checked.

A real fixture issue was found during verification: one workbook encoded a blank cell as an empty inline string. The generator was corrected to omit empty cells, and the example-import regression was rerun successfully.

These are genuine file formats containing **fictional data**, with enriched fields identified. They are not live exports obtained from provider accounts. In particular, a `.qbo` file is a bank statement; it is not a QuickBooks Online company file or an open-invoice API export. Compatibility with actual client reports remains a separate acceptance scope.

## Expected five-client results

| Case | Bank rows | Suggestions awaiting review | Exceptions |
| --- | ---: | ---: | ---: |
| QBO · Professional services | 7 | 2 | 5 |
| QBO · Stripe settlements | 4 | 2 | 2 |
| QBO · Shopify settlements | 2 | 1 | 1 |
| Xero · Supplier payments | 4 | 2 | 2 |
| Xero · Review exceptions | 4 | 1 | 3 |
| **Total** | **21** | **8** | **13** |

Before review, all 21 bank rows remain unresolved. Accepting the eight eligible suggestions locally allocates 12 distinct open items, leaving 13 bank rows and 10 of 22 open items unresolved. Save/reopen preserves valid review decisions. Different currencies are never added into a single monetary total.

Representative arithmetic remains unchanged:

- A 1,000 payment explicitly references two invoices for 600 and 400.
- A Stripe payout of 970 is supported by 1,000 gross less 30 in reported fees. A second payout includes a signed refund: 1,000 − 30 − 200 = 770.
- A Shopify payout of 440 is supported by 500 sales − 15 fees − 50 refund + 5 explicitly supplied adjustment.
- Repeated Xero remaining balances retain the underlying source records but count the same authoritative balance once.

## Automated verification

**123 tests passed; 0 failed; 0 skipped.** All defined automated gates passed. Unexecuted acceptance scopes are not counted as passes.

| Test family | Passed / executed |
| --- | ---: |
| Independent boundary review | 3 / 3 |
| Import and normalization | 28 / 28 |
| Assembled-UI workflows | 5 / 5 |
| Assembled-UI state regressions | 7 / 7 |
| Requested UI changes and all example formats | 7 / 7 |
| Matching, state and reports | 63 / 63 |
| Independent accounting fixtures | 10 / 10 |

The assembled HTML was built before testing, exercised by the DOM harness, rebuilt afterward and compared byte-for-byte. Source, tests, examples, generator and runtime-vendor input hashes were unchanged during the verification run. DOM tests assert that the app does not make external requests.

Environment: **Node v24.24.0, Python 3.12.16, Linux x64**. Test dependencies remain pinned to jsdom 31.3.0 and JSZip 3.10.1. The runtime ZIP reader is bundled locally; the app does not fetch scripts or styles.

### Existing capacity gate

The four existing capacity fixtures were rerun, each in its own Node process with 5,000 bank rows and 5,000 rows in the other source. Comparison time includes validation, normalization, matching, context/history and save preflight. Peak memory is for the whole process.

| Scenario | Suggestions / exceptions | Comparison | Peak RSS |
| --- | ---: | ---: | ---: |
| direct-unique | 5000 / 0 | 0.811 s | 180.31 MiB |
| direct-ambiguity | 0 / 5000 | 1.111 s | 173.18 MiB |
| payout-ambiguity | 0 / 5000 | 1.840 s | 223.66 MiB |
| large-payout-conflict | 0 / 5000 | 1.009 s | 214.77 MiB |

These measurements on INTEL(R) XEON(R) PLATINUM 8573C are not a performance guarantee for an average PC, native browser or production system. All ambiguous/conflicting capacity fixtures returned zero proposals.

## Limits and acceptance scopes

| Scope | Status |
| --- | --- |
| Native desktop-browser layout, focus, file dialogs, downloads and CSP | **NOT RUN.** Controls and downloaded content were exercised in jsdom. A native Chromium test could not be run because the browser binary was unavailable; its installation download was blocked. |
| Native Excel or Google Sheets interpretation | **NOT RUN.** XLSX containers and stored values were read by the application importer; this is not native spreadsheet testing. |
| Real QBO/Xero/Stripe/Shopify client exports | **NOT RUN.** No real client exports were supplied. |
| Accountant-labelled reconciliation accuracy and five-real-client pilot | **NOT RUN.** The examples are intentionally fictional and do not establish a production accuracy percentage. |
| Live APIs, authentication, background alerts, multiuser identity and accounting posting | **NOT IMPLEMENTED.** These remain outside this limited demonstration. |

The local review history records self-declared names and times. JSON is editable and is not an authenticated multiuser accounting audit. There is no automatic disk persistence: download workspace JSON and verify it before closing the app. Changing a source or rule clears affected current decisions/history after the existing visible confirmation; retain earlier saved workspaces for historical evidence.

## Reproduce and identify the release

After installing pinned developer dependencies with `npm ci --ignore-scripts` inside `tests/`, run `python tests/verify-release.py` from the package root. This rebuilds the HTML, checks JavaScript syntax, runs all TAP/JUnit tests and capacity fixtures, checks unchanged input hashes and confirms a reproducible final HTML build. Ordinary users need none of these developer tools.

The optional example generator is `tools/generate-example-files.py` and uses openpyxl 3.1.5. It is not needed to use the already supplied examples or run the JavaScript importer tests.

Evidence inside the ZIP:

- `docs/testing/all-tests.tap` and `all-tests.xml`: raw results.
- `docs/testing/verification-evidence.json`: family counts, input/build/report hashes and unexecuted scopes.
- `docs/testing/capacity-results.json`: per-process capacity measurements.
- `examples/EXPECTED-RESULTS.json`: independent accounting expectations.
- `examples/CASE-MANIFEST.json`: file variants, mappings, reader options and case outcomes.
- `MANIFEST.sha256`: complete packaged-file integrity inventory.

Tested standalone HTML: **444,203 bytes**. SHA-256:

```text
2066f098be11f3468d4ae3aba8561be29e2242b6375ca8536d4b0612faa7291b
```

Packaging verifies archive CRCs and every entry against the manifest, checks the example-guide links, and confirms that the standalone HTML and report match their copies in the ZIP.
