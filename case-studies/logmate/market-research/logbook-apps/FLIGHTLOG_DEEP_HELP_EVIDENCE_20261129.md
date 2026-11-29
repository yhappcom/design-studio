# FlightLog — current official documentation deep review
2026-11-29 | External-source provenance only. Independent application synthesis: ../../LOGBOOK_DEEP_HELP_REVIEW_20261129.md. Do not transfer proprietary visuals, copy, labels, code or templates into product specifications.

## Corpus and limits
Official current guide https://flightlog.io/docs/index.html; sidebar 30 distinct article paths, v3 migration section and current-version roster parsing note inspected. Legacy /documentation/ and /docs-V3/ aliases not counted separately or assumed equivalent. All 30 article URLs returned accessible content; 22 core/operator-related articles received detailed workflow review (including overview/installation/map), eight peripheral tool pages screened for scope. Some peripheral text retrieval was excerpted, not full method review. Longer core articles reopened for middle sections. No native app execution, original OFP/CSV/iCal, screen/video inspection, legal rule validation, source code or runtime test. Vendor assertions are not independent acceptance.

## Overview and setup (4)

| Official manual | Documented behavior | Disposition / open condition |
|---|---|---|
| [index](https://flightlog.io/docs/index.html) | Current v3 guide describes logging, fleet, stats, limits, tool and carrier integrations; introduction says seven migration apps but detailed import table has more variants. | Use detailed versioned sections, not overview count. |
| [getting-started/installation](https://flightlog.io/docs/getting-started/installation.html) | iOS 16+, Android 8+; free entry cap, premium export/sync/OFP/advanced features. | Not evidence of managed PWA parity; pricing not adopted. |
| [getting-started/first-launch](https://flightlog.io/docs/getting-started/first-launch.html) | Name, default CPT/FO/OPL/INS/STG role and home base; downloadable regular (runways >1500m) or complete airport data; v2 migration via server/Dropbox. | Zero-configuration entry maintained; reference readiness and user role distinct; no guessed role or mandatory download. |
| [getting-started/navigation](https://flightlog.io/docs/getting-started/navigation.html) | Side menu groups Logbook, Tools, Data and operator-specific mode; header status; manual/system dark appearance. | Keep current LogMate navigation; do not replicate carrier-specific menu or badges. |

## Logbook (8)

| Official manual | Documented behavior | Disposition / open condition |
|---|---|---|
| [logbook/flights](https://flightlog.io/docs/logbook/flights.html) | Reverse chronology, 50-record pagination, UTC actual OUT date and +/-1 indicator versus schedule; search by code/registration/date, month filter, pull refresh may apply updated OUT/IN; lock icon; swipe-delete unrecoverable without backup. Entry types Flight/Simulator/General; defaults from profile; separate scheduled/actual clocks, taxi, stand, crew, PF/PM, approach, night, IFR and personal counts. Detail previous/next arrows. Next-leg carries date, aircraft, crew, role, departure from prior ARR/stand; return swaps airports; clears times/weather/approach. PDF share prefill. Airport performance details and attachments of route data. | Context-only continuation candidate; no carried actuals, copied credits or auto-schedule writes. Preserve operational date and original time basis. Delete per current contract. Prior/next detail navigation research; avoid adding performance/navigation features. |
| [logbook/aircraft](https://flightlog.io/docs/logbook/aircraft.html) | Registration normalization and lookup, ICAO designator/variant picker, engine/pilot/jet/sim classification, stats per aircraft. Editing type code/name automatically updates all associated historical flights. Optional online enrichment/photo. | Registration history and source-backed classification proposals; no silent past mutation or unsupported global registration normalization. Type designator not rating. |
| [logbook/calendar](https://flightlog.io/docs/logbook/calendar.html) | Month grid dots by kind, badge for >=3, tap day opens detail; groups consecutive flights into rotations; optional FDP, rest and latest departure/arrival analysis. | Use independent date query; rotation/duty and regulatory results deferred, not operational advice. |
| [logbook/certificates](https://flightlog.io/docs/logbook/certificates.html) | Ten certificate types, issue/expiry/ID/notes; sorted by type then expiry; default warning threshold 90 days adjustable. | Future privacy-minimized qualification feature; do not equate expiry with legal currency. |
| [logbook/stats](https://flightlog.io/docs/logbook/stats.html) | All time/year/month/ISO week; by period, aircraft registration/type, route, function, crew (sim excluded), airport and delays. Separate full Block without relief reduction. Trends, milestone forecasts, noncore radiation/fuel/country metrics. | Use table-first current scope, full raw Block separate from credits. Query consistency and forecast uncertainty; no generic total or unsupported derivation. |
| [logbook/ftl](https://flightlog.io/docs/logbook/ftl.html) | Regulation-specific periods, actual/predicted chart, landing recency per type, rotation analysis. Text says actual OUT timestamps for accumulation but scheduled departure date for FTL date calculations. | Boundary ambiguity requires independent rule/date evidence. No numeric rule, green-safe assertion, or operational latest-time function adopted. |
| [logbook/map](https://flightlog.io/docs/logbook/map.html) | Great-circle connections, size/opacity by frequency, airports and country count from ICAO prefixes, adaptive theme. | Optional future descriptive view only; country/airport identities require verified mapping; no flight track inference. |
| [logbook/airports](https://flightlog.io/docs/logbook/airports.html) | Regular/complete download, AIRAC version, airport search by IATA/ICAO/name, timezone name and DST-aware offset; displayed current offset versus event date distinct; runway and other performance data, notes, complete asset cycle check. | Versioned offline reference, verified aliases, event-date TZ if approved, no current offset for historical clock, no operational nav/performance features. Preserve last good assets. |

## Data (5)

| Official manual | Documented behavior | Disposition / open condition |
|---|---|---|
| [data/import-logbook](https://flightlog.io/docs/data/import-logbook.html) | Format grid, source export instructions, file preview count/range/aircraft/duplicates; CSV/TSV delimiters and units vary by source/version. Manual mapping previews 5 rows and saves mapping, date/duration autodetect with override. Matches by date+DEP+ARR, default skip or replace/all. Backfills missing scheduled/real and OFF/ON from OUT/IN. Repeated headers/subtotals excluded in specific school profile; optional aircraft CSV enrichment. | Critical reject coarse identity and guessed endpoints; preserve typed source provenance, review exact mappings and units. Preview scope and per-field reconciliation. Source-specific adapter tests. |
| [data/import-roster](https://flightlog.io/docs/data/import-roster.html) | Choose format/prefix/device calendar/date range. Flight/ground/leave/sick/reserve/sim categories. Manual iCal extracts flight number/route from title then location/notes and start/end; version-specific parser change. Named formats incl CAE Crew Access, Leon, AIMS, NetLine, CrewMoto; latter surname matching and PIC fallback without role; some formats skip nonflight; Ryanair email paste. Calculates night on import and may auto-create aircraft. | No direct HTTPS support inferred from calendar read. Preserve separate roster event semantics, no actual creation/time or role inference; verify each format and identity, duty classification and effective profile. |
| [data/sync](https://flightlog.io/docs/data/sync.html) | Server and Dropbox compare timestamps, transfer newer dataset; force save/restore, server delete independent local data; latest expiry used for duplicate certificates in web doc; legacy share if files exist. | Do not adopt whole-dataset timestamp authority or expiry dedup; same-UID operation Delta/restore generation and independent backup. |
| [data/export](https://flightlog.io/docs/data/export.html) | CSV fields and aircraft CSV; native A4 landscape PDF eight layouts/summary choices, actual OUT date fallback scheduled date, simulator crew values zeroed, per-page totals including pre-filter hours, sequential pages and 8–30 rows, personal signature/OS share. | Existing approved canonical page chain separate from selected report; explicit carry-in context, no fabricated zero or scheduled→actual date, exact typed field scope; no competitor layout copied. |
| [data/settings](https://flightlog.io/docs/data/settings.html) | Role/base, theme, IATA/ICAO view, regulation, report/post-duty offsets, third-party/operator integrations, paired ratings, previous totals, user/device IDs. | No default duty credit or mixed-fleet rules; separate prior experience, display setting, source identity and current values; avoid credential collection. |

## Carrier-specific (3)

| Official manual | Documented behavior | Disposition / open condition |
|---|---|---|
| [airfrance/hub](https://flightlog.io/docs/airfrance/hub.html) | Operator authentication, flights/certificates/fleet/salary import; planning-only or full M-3 to M+1, full overwrites unlocked existing fields. OFP enrichment, +/-1 day match, result counts. | Important overwrite risk; no lock burden on user; source authority/date matching reviewed; no private portal credential integration. |
| [airfrance/profile](https://flightlog.io/docs/airfrance/profile.html) | Operator career assignment/grade/rating release/seniority/qualification info, lock prevents sync overwrite. | Outside V1; separate source-provenance and private profile. |
| [airfrance/salary](https://flightlog.io/docs/airfrance/salary.html) | Monthly activity/rotation view, NightStop sends next 7 days after import, salary/TSV, activity legend. | Defer payroll/social tools; no automatic cross-service disclosure. |

## Advanced (2)

| Official manual | Documented behavior | Disposition / open condition |
|---|---|---|
| [advanced/ofp-import](https://flightlog.io/docs/advanced/ofp-import.html) | Automatic detection of Lido/Air France or NavBlue PDF; share from another app, fields include date/route/aircraft/scheduled and alleged actual OOOI, taxi/crew and operational pack. Existing match choices full update (remarks/existing scheduled preserved), route-only, view; new flight creation. Registration reuse/automatic create; waypoint server lookup. | Research Share to LogMate and exact source-profile admission. Plan/actual distinction cannot be assumed; no full overwrite or unknown registration auto-resolution. Avoid unnecessary operational pack retention; no parser supported claim. |
| [advanced/migration](https://flightlog.io/docs/advanced/migration.html) | v2/v3 compatible format claimed; same account server or Dropbox restore transfers flights/aircraft/certificates/settings; airports separately downloaded; compare count/totals afterward. | Actual restore verification, schema/UID/generation/coverage and local assets; no cross-version guarantee without test. |

## Peripheral tools (scope screening) (8)

| Official manual | Documented behavior | Disposition / open condition |
|---|---|---|
| [tools/wx-briefing](https://flightlog.io/docs/tools/wx-briefing.html) | Route-specific weather/NOTAM/vertical display and overlays. | Out of core logbook scope; no operational guidance adopted. |
| [tools/divert](https://flightlog.io/docs/tools/divert.html) | In-flight position sources, tactical weather, diversion decision support and experimental AI assessment. | Out of scope; do not rely on unverified operational advice. |
| [tools/crar](https://flightlog.io/docs/tools/crar.html) | FIR rules reference with downloadable data and update cycle; disclaimer. | Out of scope; no operational reference adoption. |
| [tools/calculators](https://flightlog.io/docs/tools/calculators.html) | Unit conversion and aviation calculation utilities. | Out of scope; no formula adopted. |
| [tools/crew-rest](https://flightlog.io/docs/tools/crew-rest.html) | Duty input, rest calculation, cached inputs, rest patterns and estimates. | Later research only with approved operator/regulatory evidence. |
| [tools/fatigue](https://flightlog.io/docs/tools/fatigue.html) | Subjective fatigue self-report and estimated schedule-based model. | Out of scope, no fitness-for-duty determination. |
| [tools/space-weather](https://flightlog.io/docs/tools/space-weather.html) | Geomagnetic and solar-weather displays. | Out of scope. |
| [tools/world-monitor](https://flightlog.io/docs/tools/world-monitor.html) | Situational-awareness feeds and airport delay badges. | Out of scope. |

## Contradictions, high-risk assumptions and research value
1. The intro's app/format counts differ from detailed import rows (old/new vendor profiles and manual mapping included). Use exact source profile, not marketing numbers.
2. Date for flight list and PDF is actual OUT UTC, PDF fallback scheduled; FTL section uses actual OUT for accumulation but scheduled date for date calculation. Do not infer same date basis; independent tests needed.
3. Whole-dataset timestamp sync and force restore described. Not enough to establish conflict/replay integrity or current bug incidence.
4. External refresh and operator-specific full sync overwrite unlocked values; require independently protected canonical actual facts in LogMate. Do not make user lock every record.
5. Aircraft reference update propagates into linked history; separate current reference and recorded observation. ICAO reference does not prove regulatory type rating or role credit.
6. Calendar subscription ingestion from device calendar is distinct from direct feed transport. OFP extraction and candidate creation do not certify actual time semantics. No representative files verified.
7. Full Block statistical sum excludes relief deduction, but generic personal credit and jurisdiction-specific rules remain separate. No vendor numerical regulatory limit or calculation is adopted.
