# CrewLounge PILOTLOG 6.1 Android — package research consolidation
2026-11-30 | LogMate-specific evidence supplement | static research, not runtime acceptance or product approval

## 0. Purpose, authority and evidence levels
Consolidates the four package-analysis chat rounds into one retrieval record and cross-product comparison baseline. Prior official-help evidence remains separate: [CrewLounge evidence 01](CREWLOUNGE_DEEP_HELP_EVIDENCE_01_20261129.md), [02](CREWLOUNGE_DEEP_HELP_EVIDENCE_02_20261129.md), [supplied manual verification](SUPPLIED_MANUAL_FOCUSED_VERIFICATION_15_20261130.md). [Existing 24-control handoff](../../LOGBOOK_FINAL_APPLICATION_HANDOFF_24_20261130.md) and [product reconciliation](../../LOGBOOK_PRODUCT_RECONCILIATION_20261130.md) retain their original scope. Do not increase H01–H169, 24 controls, 16 proposed acceptance scenarios, 46 Work or 130 CMD counts on account of this supplement.

Product authority re-read at main `91c806d1558070ebd9a2e7e62beffe413d7ecee3` (PR #137 integrated): [MASTER](https://github.com/yhappcom/logmate/blob/91c806d1558070ebd9a2e7e62beffe413d7ecee3/MASTER.md). V1 bounded foreground/local/reviewed OOOI Scanner scope confirmed by Main integration; implementation, source profiles, W/C registration, device feasibility and acceptance OPEN. W008/C029 and C030 are common calculation/save/validation only, separate owner approval required. C029 NOT STARTED; #129 protected. No product, Figma, automation or security-study changes. Roster planning, portal automated login, broad OCR and unreviewed auto-save remain outside V1.

Evidence vocabulary:
- RECHECKED: original supplied XAPK examined directly in this consolidation; reproducible measurements below.
- PRIOR STATIC REPORT: specific observations reported in the four preceding chat rounds; not independently reproduced at method/branch level in this consolidation. Retain as leads, not runtime fact. Earlier analysis scripts were not retained, so exact DEX offsets and reproducible cryptographic transcripts are missing.
- DOCUMENTED (prior report): previously reported official documentation; reopen exact current official source before a competitive availability claim.
- INFERRED: interpretation of static findings, not observed behavior.
- PROPOSED / NOT RUN: synthetic test or design advice.
- NOT VERIFIED: no adequate evidence. An absent recognizable SDK name is not proof of absent functionality.
No competitor APK, decompiled code, resource/data dump, credentials, or company operational sample is committed.

## 1. Source and fresh recheck
| Item | RECHECKED |
|---|---|
| User-supplied filename | PILOTLOG+-+CrewLounge+AERO_6.1_APKPure.xapk |
| SHA-256 | fef284c2e64aa7f6221dedfd71a5c4dd4bf3bd1258a788b0760bc007bf1e1bfe |
| Size | 215212889 bytes |
| XAPK manifest package/version | pilotlog.crewlounge.aero / 6.1 / 202601014 |
| Manifest min/target SDK | 21 / 36 (XAPK metadata, not independent Android binary manifest reparse in this round) |
| ZIP APK entries | 20 (base plus 19 split entries; ARM64, language, density) |
| Base DEX | 5; class_defs_size 7656 + 2 + 8549 + 6686 + 6575 = 29468 definitions (not unique functional classes) |
| Embedded DB assets | db52_PILOTLOG.db and db52_PILOTLOG_old.db, each 6290432 bytes, identical SHA-256 47d7d4b8a44f97f1014c8b8fe0778158351cdd1b46ec86a791d69bbbe34e8e4c |
| SQLite | both quick_check ok, user_version 1, 42 tables, no table with Roster in name |
| Flight | 76 columns, 0 rows |
| Airfield | 19 columns, 40000 rows (not distinct verified airports) |
| Aircraft/Pilot/Duty | 33/18/18 columns; 3/2/0 rows |
| SettingConfig | 6 columns, 160 rows |
| Embedded guide/report config | assets/crewlounge.pilotlog.userguide.pdf 3790358 bytes; assets/report_types.json 108488 bytes |

Method: Python zipfile, SHA-256, DEX header class_defs_size at byte 96, SQLite PRAGMA/table/count queries on temporary read-only immutable copies. Initial in-memory deserialization could not open the database (OperationalError); immutable read-only copy succeeded for both, temporary directory automatically removed. Original unchanged. Do not infer production schema, user data or database lifecycle from seed contents.

Prior report: all 20 APKs passed custom v2 RSA PKCS#1 v1.5 SHA-512 signature and content digest verification, same certificate, altered-byte negative control failed. This consolidation does not rerun that verification. Official apksigner verification, full scheme policy and official Play signer comparison remain NOT VERIFIED. Provenance is a third-party XAPK; exact latest official release not certified.

## 2. Consolidated findings and disposition
Identifiers CL01–CL15 are research retrieval IDs only, not official Work/CMD/H IDs. All method-level statements below are PRIOR STATIC REPORT unless explicitly marked RECHECKED. Product navigation uses existing Studio 24 controls; no new scope.

| ID | Area / evidence anchor | Finding and limit | Product disposition |
|---|---|---|---|
| CL01 | Platform/dependencies: GeckoView/libxul.so, AndroidX, RxJava, Coroutines, GreenDAO, Retrofit/OkHttp, AWS/Firebase | Native Android with embedded browser components; reported libxul ~146.4 MB, base ~44.92 MB, ARM64 split ~166.27 MB. Presence alone does not prove usage; no Flutter/RN markers found by earlier search. | MAINTAIN: no wholesale framework/DB/browser substitution. C12/C17. |
| CL02 | FlightUtils, finishOutInHours, finishTakeOffLanding, TimeUtils.calcTotalMinute | Reported OUT/IN and OFF/ON distinct paths; integer, 5-min and 6-min precision modes, 1440-minute rollover; OUT/IN invalid result skips update while a negative OFF/ON result can map to 0 in a specific path. Caller conditions and UI outcomes unresolved. | MAINTAIN: exact integer minutes, explicit dates/dayOffset/clock basis, zero distinct from missing, no storage rounding. C04, W008. |
| CL03 | getFlightDataFromUI, onFinishInput | Reported separate UTC event clocks and screen-derived Total/Air Time values on save; calculation path updates display/value without explicit manual-origin check in that method. Actual overwrite, clear, reopen policy NOT VERIFIED. | VERIFY: C029 explicit manual/derived provenance, transition policy, no stale/recomputed overwrite or inference. C03/C04. |
| CL04 | calculate5TimeFields, autoLoadFunctionTime/XC/ActualInstrument/Relief/ConditionTime, calculateNightTimeData | Five fields concern role/relief credit, not OOOI; conditional downstream autofill exists. Night uses route/time/taxi components; exact solar method unresolved. | MAINTAIN: separate observed clocks, derived duration, personal credit and events. Do not infer PIC/SIC/Night/Instrument/PF/PM from actual times. C05/C06. |
| CL05 | validateAllFields, validate12TimeFieldsExceedTotalTime, validate4UserFieldsExceedTotalTime | Separate checks for required fields, duplicate, time ordering, credit duration, average and dialogues. Specific hard-block/confirm cases and tolerance NOT VERIFIED. | MAINTAIN: typed error/warning distinction; exact mismatch confirmation; no competitor duplicate policy imported into independent manual CREATE. C03/C05/C15/C24. |
| CL06 | autoFillPlacesForFlightNumber | Reported local query by flight number, most recent UTC date; fill path when both route fields empty. Not external timetable proof. | CANDIDATE: explicit route suggestion with provenance, no unconditional historical route overwrite. C02/C07. |
| CL07 | savePasteData/performPasteData | Reported previous-input preferences and multiple selectable/conditional context fields; actual Copy scope not verified. | CANDIDATE: Next Leg previous ARR→DEP reviewed context only, distinct from any Copy Flight. No automatic copied clocks/roles/events/flight-number increment. C02. |
| CL08 | SettingConfig, aircraft defaults | RECHECKED 160 seed rows; earlier group counts 62/44/42/12 and default flags reported, not independently regrouped here or proof of new-account defaults. | MAINTAIN: global, reference and per-record responsibilities; stable Custom IDs and no retroactive mutation. C07/C24. |
| CL09 | PreviousExperience, DatabaseManager.insertFlight | Earlier report of Previous Experience using Flight-model persistence with special querying/classification. Exact totals/row counts/output behavior unresolved. | MAINTAIN: separate baseline/actual record storage and cutoff, no synthetic flight or arbitrary allocation. C09/C10. |
| CL10 | SQLite and migrations | RECHECKED seed schema 1/42 tables/76 Flight columns, zero flight rows, duplicate identical seed DBs, no Roster table. Reported migrations through V7 (notes, query tables, duty percentage, cargo). Actual runtime schema not proven. Earlier claim of 29-column Roster table is superseded. | MAINTAIN: preserve versioned migration, historical identity and typed custom lifecycle; no schema replacement. C07/C08/C24. |
| CL11 | RosterDownloadManager, downloadAirlineJsRx, downloadRosterEventRx, parseHtmlContent, handleParsePdfByCrewlounge, parseTextOffline | Reported separate JS/event downloads and RxJava combination, WebView/GeckoView capture/bridge and parser paths. Exact airline coverage, offline end-to-end, direct ICS and server role NOT VERIFIED. No Roster seed table. | MAINTAIN: authorized file + direct ICS + Source Adapter research; planned separate from actual, explicit candidate review. No portal automation or live roster V1 approval. C11–C13. |
| CL12 | DatabaseManager, insertOrReplace, Small/Full Sync, RecordDelete/ImageDelete, JWT/AWS calls | Reported local save and sync/deletion paths. Transaction scope, conflict policy, retries, idempotency and actual server behavior unresolved. | MAINTAIN: canonical revision/outbox, distinct manual CREATE, same-op replay, owner-safe backup/recovery. C15–C17. |
| CL13 | AdvancedQuery, report_types.json, export web activity | Earlier reports of 13 report groups/170 registered definitions and 4 query groups/48 labels; fresh check confirms resource file length only. Registered definition is not a working/legal output profile. Actual evaluation/export offline not verified. | MAINTAIN independent report projection; CANDIDATE saved query/report preview; exact scope, no canonical mutation. C19–C21. |
| CL14 | CAMERA permission (RECHECKED XAPK metadata), OCR search | Earlier package search did not identify ML Kit/Tesseract/CameraX/TFLite/ONNX; earlier official-help report indicated iOS-only ACARS Data Capture. No Android runtime/IPA, no proof of implementation absence across platforms. | VERIFY V1 approved bounded scanner: native iOS/Android and supported EFB PWA independent feasibility; local recognition, coherent sector/time context, review/apply then normal Save. C14 as amended by product PR137. |
| CL15 | Reference data | RECHECKED 40000 Airfield rows; earlier 664 models, 423 zones, 46 DST rows and TZDB asset reported. Provenance/freshness/unique IDs unresolved. | MAINTAIN licensed/versioned local reference data; never copy competitor seed DB. C07/C08. |

## 3. Decisions to carry forward — not new implementation authority
P0 existing policy and validation: explicit time/credit semantics and durable provenance in C029 decision; no null-to-zero substitution; no implicit recalculation on reopen/config change; separate Previous Total; user review/normal Save; scanner feasibility on each target independently. C029/C030 cannot start through this research.

P1 candidates requiring owner decision: historical route suggestion, context-only Next Leg, optional separate Copy Flight (not approved), saved search, read-only integrity review, report preview, reference retirement/history. Keep suggestions distinct from stored actual evidence. Current approved Home/navigation, work inventory and output profile scopes unchanged.

Do not adopt: competitor DB schema, generic auto-credit/role inference, unreviewed OCR or automatic save, proprietary code/assets/reference data, browser/portal automation, blanket automatic duplicate merge, automatic historical recalculation, server/client restructuring based merely on dependency names. Security work deferred as requested; signature/provenance checks are research quality checks only.

## 4. Targeted remaining tests (all PROPOSED / NOT RUN)
Use isolated synthetic records and permitted ordinary app functions; do not touch LogMate test AVDs containing preserved evidence, existing accounts/ledgers, actual ACARS/company data, private portals or unauthorized access. Exact app version/build, platform, edition, configuration, pre/post state and observations required. If blocked by paywall/platform/authorization, classify separately. A reference test never changes product authority.

| Test | Scenario | Evidence required |
|---|---|---|
| CL-R01 | OUT 09:10, IN 10:45, manual Block 1+40, change IN to 10:50 and then 10:55 | Auto update vs manual precedence, mismatch, no conflation of displayed vs saved values |
| CL-R02 | Clear OUT or IN; clear manual Block; reapply auto if available | Null, zero, stale value, explicit action and subsequent Save/reopen |
| CL-R03 | OFF/ON input then clear or reverse one endpoint | Separate Air/Actual behavior, invalid-result treatment |
| CL-R04 | 23:30 to 01:15 with date context; equal clocks | Rollover, dayOffset/date assumption, zero vs 24 hours |
| CL-R05 | Save explicit zero vs leave blank | Read/reopen, aggregate, output distinctions |
| CL-R06 | Change 1/5/6 minute precision mode after saved 97-minute record | Display/credit/storage changes and prior record mutation |
| CL-R07 | Two past records for same flight number with differing route; new blank or partially populated route | Suggestion source/order, override protection |
| CL-R08 | Next/copy from populated previous sector | Actual copied fields, role/clock/event/identifier exclusions, cancel |
| CL-R09 | Individual role/custom durations exceed Total, duplicate-looking independently entered flight | Hard error vs confirmable warning; no inferred product requirement |
| CL-R10 | Previous Experience plus one ordinary Flight | Count, cutoff, report/search/airport and total behavior |
| CL-R11 | Offline ordinary save, process restart, reconnect | Local durability and observable state; not server fault injection |
| CL-R12 | Offline report preview/export | Supported profile, actual file, missing network behavior |
| CL-R13 | Authorized synthetic roster file, partial endpoints and repeated import | Candidate diagnostics, actual/planned authority, batch/duplicate behavior |
| CL-R14 | iOS ACARS permitted synthetic screen, glare/blur/partial/mixed sector | Actual capture workflow, OCR offline, reject/abstain and manual fallback |
| CL-R15 | LogMate scanner independent feasibility (separate approved research/implementation only) | Native/PWA local model assets, camera permission/MDM, latency, accuracy/false accept, session cleanup, exact user review; no competitor runtime claim |

Night formula, search predicates, migrations, import duplicate criteria and sync semantics remain focused static leads only where they change a product decision. Avoid additional broad reverse engineering solely to maximize coverage; prefer cross-app corroboration and runtime tests.

## 5. Cross-product acquisition and comparison
Only supplied CrewLounge Android package verified present during this consolidation. Other target packages NOT RECEIVED here: FLYLOG.io, FlightLog (JPhi), Safelog, MyFlightbook, RB Pilot Logbook Android; CrewLounge, LogTen, ForeFlight, APDL Apple. Do not confuse acquisition-page links with files. Use official distribution or authorized unmodified package, record exact version/hash/signing/source, complete split coverage, no bypass of platform protection. Apple protected executable limits remain. No need to repeat prior document studies.

For each new app apply CL01–CL15 as comparable feature families, record package provenance, static anchor, evidence strength, limitations, independent product disposition and test IDs. Avoid counting duplicate corroboration as new H findings. Prioritize C029-relevant behavior and scanner technology, then import/roster, storage/previous total, reports/search. Stop when remaining decision gaps are explicit and further static reading has diminishing value.

## 6. RELATED DOMAIN CHECK / HANDOFFS TO OTHER SPECIALISTS
Existing integrated handoff 24 supplies the cross-specialist basis; no new universal studio rule or specialist status change. Interaction: draft/manual/derived/review state transitions, Next Leg boundaries. Content: explicit Auto/Manual/clear/unknown/confirmed language after authority is settled. Web: actual EFB camera/worker/offline and permission feasibility separate from Native. Type/Layout: existing dense numeric ledger and exact precision display contract unchanged; no new visual work. Color: do not communicate warnings by color alone. Engineering: preserve existing source/owner/atomic Save and test gates, bring C029 policy decision to owner before coding. This is a project-specific package research addendum, not new specialist curriculum.

Closeout: original archive unchanged; temporary immutable DB copies removed; no app execution, network access to competitor infrastructure, product modifications, PR/branch/worktree creation or local Mac device changes. Reproducible DEX branch and official signer verification remain open, no falsely inherited PASS. Research can continue from this record.
