# Changelog

## 2026-12-20 — Data refresh (FJC cumulative files re-posted 2026-11-24, through FY2026)

- Rebuilt from the FJC's 2026-11-24 re-post of the three cumulative IDB text
  files, which carry **new filenames** (`cv88on.zip` → `cv88on_0.zip`,
  `cr96on.zip` → `cr96on_0.zip`, `ap08on_0.zip` → `ap08on.zip`; the old URLs
  now 404). The member text files inside and therefore the `source_file`
  values are unchanged. The two closed historical files (`cr70to95.zip`,
  `ap71to07.zip`) are byte-identical to the September retrieval.
  `cr96on_0.zip` is now Deflate64-compressed (handled by the builder's
  Info-ZIP fallback). Source identities (URL, bytes, SHA-256, Last-Modified)
  are in `releases/2026-12-20/sources-2026-12-20.json`.
- Coverage advances one quarter, to the FY2026 close: civil cases terminated
  SY1988 through FY2026 and pending as of 2026-09-30; criminal defendants
  filed, terminated and pending FY1996 through FY2026 (plus the closed
  SY1970–FY1995 file); appeals terminated FY2008 through FY2026 and pending
  as of 2026-09-30. Maximum `FILEDATE`/`TERMDATE`/`DKTDATE` move from
  2026-06-30 to 2026-09-30.
- Total rows 21,119,023 → 21,264,437: `civil` 10,959,535 → 11,070,868
  (+111,333), `criminal` 7,743,962 → 7,766,413 (+22,451), `appellate`
  2,415,526 → 2,427,156 (+11,630). Growth is concentrated where it should
  be: criminal +22,451 all in FY2026; appellate +11,620 of +11,630 in
  calendar-2026 docketing (the rest in 2024–25); civil +111,376 in 2026
  filings. Eleven civil historical filing years lost a net 73 rows in all
  (largest −26 in 2023; ≤0.009% of any year) — upstream FJC/court record
  corrections in the re-posted cumulative file, within the refresh's 0.1%
  historical-preservation gate. No criminal or appellate year lost rows.
  Full per-year detail: `releases/2026-12-20/reconciliation-2026-12-20.json`.
- Regression check on the 2026-09 `v_criminal_by_year` fix holds: the view
  has no NULL `fiscal_year` bucket, its totals reconcile with the `criminal`
  table, and all 1,420,711 defendants from `cr70to95.txt` carry a
  1970–1995 `fiscal_year`. Schema unchanged (47/176/71 columns); the same
  638 malformed civil rows are skipped (counted in `_rejected_rows`);
  builder validation 23/23 PASS.
- Database: 2,684,891,136 bytes. Published with datapond-build 0.1.5
  `publish_release`: data, `DICTIONARY.md` and `release-manifest.json` in one
  verified HF commit, card pinned to that immutable revision; the previous
  release remains available at revision `bf29bd25` as rollback.

## 2026-09-16 — Initial release

- Civil (SY1988–), criminal (FY1970–), appellate (1971–) IDB extracts as a
  single DuckDB file; 21,119,023 rows, data through 2026-06-30. Harmonised
  `criminal.fiscal_year` (`FISCALYR` 1996+, `TAPEYEAR` 1970–95) so
  `v_criminal_by_year` has no NULL bucket; era-specific offense codes kept
  in separate columns; civil record-vs-case grain documented. Published at
  revision `bf29bd25`.
