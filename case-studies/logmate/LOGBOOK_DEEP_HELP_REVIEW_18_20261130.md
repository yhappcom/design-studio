# LogMate — Deep Help Review 18: Import and Migration
2026-11-30 | STUDIO ADVICE / NOT PRODUCT APPROVAL

## Scope and evidence
Read all 32 article text bodies in LogTen Import collection https://support.logten.com/en/collections/13713888-import on 2026-11-30; not all embedded screenshots, templates, or linked videos, and no app runtime. Reopened LOGBOOK_RESEARCH_CONSOLIDATED_APPLICATION_MAP_15_20261130.md (169 primary-assigned findings, not 169 separate features) and INTEGRATED_FLIGHT_LOGBOOK_RESEARCH_20261129.md sections 4–5. No new H/DH IDs, Work IDs or scope approval. Prior tranches 16/17 remain separate chat research; this file does not imply their full persistence or validation.

## Official article register (32)
Base https://support.logten.com/en/articles/ ; suffixes below identify fetched article bodies.
- 11603229-airline-reports-that-can-be-imported-in-bulk
- 11603249-aims-ecrew
- 11604205-delta-pas
- 11604343-flica-sabre-flight-log-report
- 11604486-skedplus
- 11626180-importing-data-from-other-elogbooks
- 11604678-garmin-pilot-logbook
- 11608367-myflightbook
- 11625167-rb-logbook
- 11625327-crewlounge-pilotlog
- 11625366-mccpilotlog
- 11625901-logbook-pro
- 11625985-apdl
- 11626005-flightlevel
- 11626120-zululog
- 11626140-skylog-pro
- 11626150-pilots-pal
- 11626154-flightlog
- 11626160-foreflight
- 11771743-how-to-convert-paper-logbook-into-logten
- 11771775-can-i-import-using-the-ios-app
- 11771771-logten-api-direct-data-entry
- 11771768-reviewing-your-logbook
- 11771763-duty-auto-fill-for-scheduled-times
- 11771761-importing-airline-schedules-in-logten-for-mac
- 11771759-how-to-format-a-spreadsheet-for-import
- 11771755-importing-spreadsheet-files
- 12068280-schedule-import-on-ios
- 12956325-safelog
- 12930395-flightcrewview
- 12930450-flylog-io
- 15378817-import-from-flight-schedule-pro-to-logten

Other sources: https://apps.apple.com/us/app/logten-pilot-logbook/id837274884 ; https://github.com/Coradine/logten-api (public API documentation inspected selectively, no execution); https://crewlounge.aero/files/help/crewlounge.pilotlog.userguide.pdf (physical pages 17–18 and 43–46, selected page images 17 and 46); supplied APDL PDF (physical pages 221–238, selected indexed text; public PDF exceeds web fetch size limit). NC Software vendor https://www.nc-software.com/airline-schedule-importer confirms cloud processing.

## Evidence and application deltas
1. iOS import evolved from third-party API guidance (July 2025) to beta schedule import (March 2026) to mobile import tab in 2026.3.x release notes. File sharing and supported source profiles do not prove arbitrary local CSV mapping or offline processing. Maintain advertised/documented/sample/runtime distinctions. Existing H28/41–43/111/113/137/138/140/148/156/167; W016–018.
2. Historic company activity files and planned schedule are different source authorities even from same vendor. AIMS historical CSV versus schedule HTML; FLICA historical PDF versus schedule text; Delta role/deadhead/timezone qualifiers; FlightCrewView export horizon caveat. No global company-level assumption; route through approved profiles. Existing H07–09/40/139/166; W016/017.
3. Spreadsheet format: per-batch timezone, date/duration units, quoted CSV cells, repeated headers/summary lines, header mapping, preserve blanks; distinguish crew identity/role/credited duration. No source semantic inference or global preference change. Flight Schedule Pro guidance discards incomplete OUT; LogMate should retain observed endpoint and unresolved duration meaning. Existing H03/18/21/22/105/121/150/152–155/158/165 and external import family. W008/016/017.
4. Multi-file migration: Garmin requires entries and types; RB requires flights, aircraft, people. Treat related inputs as one logical candidate batch, validate missing references, conflicts and source coverage before approved commit. Design extension candidate, not existing implementation or mandatory V1 scope. Existing H04/20/36/66/67/85/97/98/119/127/163; W011/016–018/026. Source archive DBF/SQLite/BAK/LBK conversion is staff-assisted in some cases, not verified local support. Never conflate third-party LBK with LogMate backup or ask for unencrypted files by default.
5. Source grain: APDL CSV/TSV export by day or leg; day aggregate cannot be silently expanded into fabricated individual flights. Detect scope and aggregate grain; hold or route to approved baseline semantics, not Flight. APDL export permits timezone/date/deadhead choices and composite remarks; no lossless roundtrip claim. H05/54/57/65/107/159, W006/007/016/026.
6. APDL review of planned trips permits replacement and warns against overlapping partially flown closed-out trips (manual pp 221–224). LogMate independent recommendation: protect accepted actual record, compare future planned legs at stable identity, preserve last good, no absence-as-cancellation or entire-trip deletion. Existing H07–09/40/139/166/168; W016/017. No new roster product approval. APDL cloud portal uses per-import consumption; independent source/receipt lifecycle recommended.
7. LogTen scheduled duty estimates use offset settings and an 8-hour inter-flight heuristic; never treat as legal rest authority or actual. Separate planned, estimated and observed; defer duty model. Existing H16/19/58/64/75/76/78/79/89/101/115/123/129/130/134/136/147/168.
8. CrewLounge 2023 manual supports mixed baseline + detail and staff conversion; precise minutes with optional storage rounding. LogMate retains approved integer-minute semantics and does not round stored time merely to match displayed decimal. Baseline overlap/cutoff reconciliation required; no automatic allocation. Existing H05/54/57/65/107/159 and clock family.
9. Post-import review covers type/registration/airport attributes and reporting. Add candidate receipt reconciliation of selected input/eligible/held/skipped/committed and before/after totals over same scope; no fake success or unsupported global undo. Existing H96/120/141/142/143/144, W016/017/026. No blanket auto-fill of historical credits.

## Proposed acceptance, NOT RUN
- A: multi-file source order independent; duplicate/missing reference identifiers held; no orphan or invented reference.
- B: by-day source with two legs cannot create two fabricated flights; independent baseline review.
- C: partial OUT and source Total preserve both with unresolved IN and definition; no zero or invented time.
- D: same source name but different schedule/historical profile, locale and duration unit; no global setting mutation.
- E: changed future leg in partially flown trip; actual preserved, future comparison only; incomplete snapshot cannot cancel absent leg.
- F: quoted comma/newline in remarks, duplicate header, subtotal, invalid date and ambiguous 1.30; parser never shifts columns or silently interprets duration.
- G: import twice, cancel, failure and retry; exact receipt and same-scope totals; no duplicate commit.
- H: baseline cutoff overlap; no double count; preserve original evidence.
No production, parser, device or synthetic tests executed.

## Remaining
169 IDs unchanged; mappings above are family-level crosswalk, not full semantic deduplication of every H row. Import 32/32 textual bodies accessed; screenshots/attachments/templates and actual runtime remain open. Prior reported 99/217 other-category address coverage plus 32 distinct import titles yields conditional 131/217 address coverage only, not cumulative verified body percentage. Regional guides, account/troubleshooting and remaining manual sections still open. Firecrawl credits exhausted; native web and user-provided indexed PDF used instead. No user acquisition request now. Product repository, Figma and automation untouched.
