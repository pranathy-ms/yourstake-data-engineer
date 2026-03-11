# Investment Holdings Extraction — Design Decisions & Notes

## Data Understanding
1. Start by reading the PDF statement to understand the data structure before touching code
2. The Fidelity CSVs folder is the primary data source; sample-output.csv was the key to identifying target patterns
3. Output columns must be a subset of input columns — use this to filter down to relevant tables
4. Validation anchor: 3 accounts, each must have holding information represented
5. Transaction tables (20–25) are excluded — they represent activity (buys/sells/transfers) during the period, not current holdings. Securities still held already appear in holdings tables; securities fully sold (e.g. SBRA) should not appear in output

## Account Identification
6. table-3 is the account registry — has account names, numbers, and page start numbers (pages 5, 23, 29)
7. No delimiter CSV exists for account boundaries — account numbers only appear in table-3 and transfer transaction tables
8. Using PDF page numbers to assign accounts would re-do the extraction work already done → rejected
9. **Decision: hardcode account assignment by table number ranges** (tables 13–19 → 111-111111, tables 50–53 → 222-222222, table 60 → 333-333333)

## Symbol / CUSIP Parsing
10. Symbols appear as `(TICKER)` at end of Description → regex `\([A-Z]+\)$`
11. CUSIPs appear inline as `CUSIP: XXXXXXXXX` → regex `CUSIP:\s*[A-Z0-9]{9}`
12. Symbol and CUSIP are mutually exclusive per row — try symbol first, fall back to CUSIP
13. Rows with neither symbol nor CUSIP (e.g. `ADI NET LEASE`, `SOUTHWEST ROYALTIES`) → `N/A`

## Account Label Format
- Sample output uses `{Account Type} #{Account Number}` format, not bare account number
- Full account names from table-3 are too long and include personal name (e.g. `GENERAL INVESTMENTS John W. Doe - Individual - TOD`)
- **Decision: use short manual labels defined once in TABLE_ACCOUNT_MAP**
  - `Individual TOD # 111-111111`
  - `Traditional IRA # 222-222222`
  - `Education 529 # 333-333333`

## 529 Account (table-60)
14. No Symbol/CUSIP column and no Cost Basis column in the 529 table — use `N/A` for both

## Row Filtering
15. Exclude rows where Description starts with `"Total"` — covers all subtotals and account-level totals
16. Exclude rows where Quantity is empty — covers sub-category headers (e.g. "Common Stocks", "Municipal Bonds") and continuation/detail rows (e.g. "Fixed Coupon; MBIA Insured...")
17. Confirmed: every row with a non-empty Quantity is a genuine holding — the empty Quantity rule is reliable across all holdings tables
18. "Total Holdings" (accounts 1 & 2) and "Total Value" (529) cannot be used as account boundary signals
19. "Total Core Account" is a subtotal row — cannot be used as a start-of-account signal either

## Column Mapping
20. Bond tables (17, 18, 52) have an extra `Maturity` column and merged header `Ending Market Value Accrued Interest (AI)` — treat as Market Value
21. Column renames: `Description → Name`, `Ending Market Value / Ending Value → Market Value`, `Total Cost Basis → Cost Basis`; `Symbol/CUSIP` and `Account` are derived columns
22. **Decision: name-based column matching** — find Market Value column by looking for keywords `Ending` + `Value` or `Market` in header name

## Name Cleanup
23. **Decision: Name = raw Description with Symbol/CUSIP portion stripped, nothing more**
24. Broader noise (category prefixes, rate info, stray characters) has no reliable pattern across rows — order varies, content varies — deferred to future work

---

## Future Investigation Items (PDF Parsing)
- Some holding Descriptions have sub-category labels merged in (e.g. `Asset Backed Securities FEDERAL NATL MTG ASSN CUSIP: 3136FPEX1`, `Short-term Funds FIDELITY INSTL MMKT PORT CL I (FMPXX)`) — verify against PDF whether these were parsed incorrectly or if the PDF itself has them merged
- `Ending Market Value Accrued Interest (AI)` column header merge in bond tables — verify against PDF

## Validation
- Structural checks: all 3 accounts present, each with ≥1 holding, no "Total" rows leaked, no nulls in Symbol/CUSIP, columns match sample output
- **Market value cross-check**: sum extracted Market Value per account and compare against the "Total Holdings" row (accounts 1 & 2) or "Total Value" row (529) from the source CSV — confirms extraction is numerically consistent with the statement
- Numeric values (Market Value, Quantity, Cost Basis) are parsed to clean floats before writing to output so the CSV is clean and the validation operates on real numbers
- `parse_numeric` handles: `$`, commas, trailing annotation letters (e.g. `c`, `B`, `A`), merged values (e.g. `$50,656.70 $582.57`), and non-numeric sentinels (`unknown`, `N/A`, `-`)

## Future Improvements
- Replace hardcoded table-to-account mapping with a dynamic approach driven by page numbers or another signal
- Replace name-based column matching with a more robust strategy (e.g. positional or schema-typed matching per table category)
- For rows with no Symbol or CUSIP (e.g. `ADI NET LEASE`, `SOUTHWEST ROYALTIES`), look up symbol from an external database if Symbol/CUSIP is to serve as a primary key — for now `N/A`
- Name normalization beyond symbol/CUSIP removal (category prefixes, rate noise, stray characters) — no reliable pattern across rows, could leverage an LLM or securities reference database
