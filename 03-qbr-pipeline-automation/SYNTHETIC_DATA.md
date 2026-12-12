# Synthetic TCP audit test data

All records are fabricated. These files are NOT anonymized production exports. No source customer names, employee names, opportunity names, narrative notes, monetary values, or account relationships were carried into the generator. Amounts are independently generated; incidental numeric equality is possible and is not a production mapping. Public product labels, column headers, categorical vocabulary, and formatting conventions are retained for parser compatibility. Test distributions are deliberate, not fitted to confidential production distributions.

## Files
- `SIMULATED_TCP_Combined.csv`: 5,000 rows; 22-column union schema. Contains the original 1,000 generated rows plus 4,000 appended synthetic rows (2,400 audit-style and 1,600 closing-style; seed 91743; opportunity numbers 001001–005000). The original 1,000 rows were preserved unchanged. The separate fixture files below remain at their original sizes. Closing-style rows intentionally leave Net New ACV and its currency blank because those columns are absent from the original closing report schema.
- `SIMULATED_TCP_Audit.csv`: 600 rows; exact 22-column general audit header/order.
- `SIMULATED_TCP_Closing_Audit.csv`: 400 rows; exact 20-column closing audit header/order.

UTF-8 with BOM; comma-delimited, standard CSV quoting, CRLF record terminators. Use a real CSV parser, not splitting lines: some quoted cells contain embedded newlines and commas.

## Data conventions
- Opportunity names begin `SIMULATED-` and contain only reserved `.example.test` account domains. These are nonproduction addresses.
- People use numbered placeholders such as `Synthetic AE 001` and `Synthetic SE 001`. They are not mapped to source employees.
- Repeated account and SE assignments permit grouping, counting, and ownership-join tests.
- Currency is USD. Monetary cells are decimal strings with two fractional digits. ACV is nonnegative; Net New ACV can be zero or a simulated negative adjustment.
- Close dates use M/D/YYYY; engagement-created dates use MM/DD/YYYY. Dates span October 2026 through June 2027.
- `SE Member Names` is semicolon-delimited and sometimes blank.
- `SE Technical Engagement Last Modified` contains a synthetic modifier name, not a timestamp, matching the observed export semantics.
- Notes/history include multiline text, quotes, commas, and Unicode. History entries use DD/MM/YYYY HH:MM inside brackets.
- Blank fields and deliberately inconsistent engagement fields test audit rules. This is not a strictly valid Salesforce-import fixture or an authoritative picklist reference.
- No live URLs, Salesforce record IDs, credentials, or production domains are included.

## Regenerate
From the workspace root:

```sh
python3 generate_synthetic_tcp_data.py
```

Running this command overwrites the files with the original 1,000-row baseline; it does not preserve the appended 4,000 rows. Defaults: 600 audit rows, 400 closing rows, seed 41729. To generate a fresh 5,000-row set instead, use `--audit-rows 3000 --closing-rows 2000`. Override with `--audit-rows`, `--closing-rows`, `--seed`, and `--output-dir`. The standard-library-only generator does not read source exports or call a network service. It verifies output schemas, row counts, unique opportunity names, and CSV round-trip parsing.

## Checks performed
- Individual generated header names and column ordering exactly match the corresponding uploaded files.
- No generated identity or free-text cell reused an exact nonempty value from the corresponding source columns.
- Combined data: 16 negative NNACV cases, 411 multiline next-step cells, and 704 multi-SE records with the default seed.

Synthetic outputs may be shared without the source exports. Do not bundle the original attached reports or earlier customer pipeline reports when sharing these fixtures.
