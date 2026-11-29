# FLYLOG.io — official help corpus deep review
2026-11-29 | External-source provenance only. Do not copy product terminology, UI, assets, schema or these external source notes into LogMate implementation specifications. See independent application synthesis ../../LOGBOOK_DEEP_HELP_REVIEW_20261129.md.

## Coverage and method
Official help https://www.flylog.io/help; seven topic indexes /help/topic/getting-started, import-flights, log-flights, compliance, export-reports, maps-navigation, account-billing. Web index initially listed 45 entries; Simulator Time was additionally discovered in article-side navigation and a second index retrieval. Deduplicated 46 article URLs. All 46 returned non-empty article body via text retrieval, and seven longer articles were reopened to inspect omitted sections. Images, videos, underlying source files, paid app execution, legal/regulatory authority and exact current backend behavior were not tested. AIMS report details in embedded materials remain unverified. Source descriptions are independent paraphrases; no quoted UI text beyond short functional identifiers. Vendor assertions are not verified implementation evidence. Article date mostly not supplied; accessed 2026-11-29. Rows reflect this retrieval snapshot, not all possible hidden/support-business content.

## Getting started (5)

| Official article URL | Documented workflow or restriction | Independent disposition / gap |
|---|---|---|
| [creating-account](https://www.flylog.io/help/creating-account) | Google/Apple/email; same provider and email required; Apple private relay discouraged by vendor. Different method may yield empty account. | Do not discourage privacy-preserving Apple ID; verify UID/provider identity and recovery. |
| [free-trial](https://www.flylog.io/help/free-trial) | 50 flight records, 3 paper image scans, maximum 12 months; unpaid trial account/data deletion described. | Trial limits/retention not adopted; protect export and distinguish expiry from deletion. |
| [logbook-settings](https://www.flylog.io/help/logbook-settings) | Authority, display UTC/local, crew code, default role, duration display, public CV, record lock, user fields. | Separate display zone from source zone and record date; default role draft-only; no public profile default. |
| [user-section](https://www.flylog.io/help/user-section) | Profile contains account, billing, backup, history, import, tools; restart-data deletion separate from logout/account deletion. | Preserve existing Settings scope; destructive intents must not be conflated. |
| [aircraft-simulator](https://www.flylog.io/help/aircraft-simulator) | Registration lookup, explicit model fallback/generic, stats and linked flights, archive/duplicate/delete, image lookup. | Owner-scoped reference suggestion, explicit selection, non-destructive archive candidate; no unverified historic rewrite. |

## Import (11)

| Official article URL | Documented workflow or restriction | Independent disposition / gap |
|---|---|---|
| [import-options](https://www.flylog.io/help/import-options) | Paper extraction, cumulative starting values, airline export import, migration, standard template or mapping. General PDF import discouraged; named exceptions separately documented. CrewConnex named, exact deployment/ICS not described. | Maintain distinct source adapters and previous totals; no blanket PDF, direct-feed or deployment support claim. |
| [airline-pilots-imports](https://www.flylog.io/help/airline-pilots-imports) | Select airline/system, see app-specific download steps, upload generally CSV/TXT, some require crew code; support contact for gaps. | Per-profile instructions and secure local mapping. 150+ claim not independent validation. |
| [aims-ecrew](https://www.flylog.io/help/aims-ecrew) | CSV/PDF/HTML reports described, choose AIMS adapter in import menu; text lacks exact report table details (embedded media not inspected). | AIMS source-profile candidate; obtain original samples and field meanings before approval. |
| [automatic-downloads](https://www.flylog.io/help/automatic-downloads) | File-based approach; vendor rejects credential storage/scraping, says employer automatic sync unavailable because API/policy/access issues. | Authorized ICS/public API distinct from credential harvesting; no portal automation without permission. |
| [acars-import](https://www.flylog.io/help/acars-import) | Web/mobile Add action; photo or existing image, HEIC, whole readable screen, prefill and manually verify/save. ADS-B registration enrichment for flights <=30 days when found. | Existing live scanner candidate; web photo support does not prove live auto-trigger/offline/on-device inference. No inferred aircraft without review. |
| [flight-track](https://www.flylog.io/help/flight-track) | Lookup by date and registration/flight no; recent prefill; select result and review/save; gaps from coverage; track retained as attachment and removable. | External estimated/observed provenance; not authoritative gate times or pilot activity; no required track storage. |
| [paper-logbook-scanner](https://www.flylog.io/help/paper-logbook-scanner) | Two-page landscape image, select/crop, confirm extraction, review each row/delete candidates, compare paper totals; poor handwriting/glare/layout limitations. | Separate page OCR research; baseline/subtotal classification, no forced reconciliation, private local default; no accuracy claim. |
| [migrate-from-elogbook](https://www.flylog.io/help/migrate-from-elogbook) | Choose source app, export and upload TXT/CSV; alternatively starting totals; support assistance. | Versioned source profile, no blanket auto-parser claim. |
| [custom-bulk-import](https://www.flylog.io/help/custom-bulk-import) | CSV template or column mapping; required date, DEP, ARR, type, registration, Block, day landing column. Dates yyyy-MM-dd or dd/MM/yyyy; duration HH:mm, HH:mm:ss or decimal. Optional distinct IFR/IMC/hood, role time, FSTD, events, crew, flight number, private note and remarks; template/header exactness guidance overlaps mapping guidance. | Preserve absent vs zero, exact unit/seconds policy, typed semantics and stable identity; private-note output scope only if approved. Required column does not mean mandatory positive value. No competitor schema adoption. |
| [starting-with-opening-totals](https://www.flylog.io/help/starting-with-opening-totals) | Authority-selected overall time/count/FSTD; optional type totals; historic entries may be added later. Allocation/cutoff behavior not specified. | Existing baseline and allocation rules prevail; no double count or estimated date distribution. |
| [custom-legacy-data-imports](https://www.flylog.io/help/custom-legacy-data-imports) | Unsupported/legacy files converted by staff for one-time fee, CSV/TXT/Excel; not normal subscription. | Separate assisted migration from automated parser capability; no fee adopted. |

## Flight logging (10)

| Official article URL | Documented workflow or restriction | Independent disposition / gap |
|---|---|---|
| [flight-logging](https://www.flylog.io/help/flight-logging) | Manual date/airports/block/aircraft/role/approach/counts; recent prefill, form options, auto night, web live authority-format preview, signatures/fees/passengers/files; split fractions; PF/PM toggle can assign counts. | Keep existing compact/expanded entry, independent recorded quantities, role suggestion only; evaluate read-only preview and contextual options, no inferred counts or proration. |
| [logging-duty-time](https://www.flylog.io/help/logging-duty-time) | Report/release with flight or separate ground/reserve/positioning duty; augmented seat share fractions and full duty. | Separate duty model; raw Block never reduced by assumed seat share; verified company credit only. |
| [touch-and-go](https://www.flylog.io/help/touch-and-go) | Add multiple airport/approach and circuit/touch-and-go counts to one training record. | Structured attempt research; separate airline sectors, don't derive landings from PF or approaches. |
| [custom-fields](https://www.flylog.io/help/custom-fields) | Create counter/duration in settings, toggle per form, values aggregate. | Retain existing Text/Count/Duration stable IDs; no arbitrary decimal/units expansion. |
| [labels](https://www.flylog.io/help/labels) | User flight labels, aircraft-profile labels automatically attached, filter and totals. | Optional metadata candidate; clarify snapshot/effective date; no historical reclassification. |
| [batch-operations](https://www.flylog.io/help/batch-operations) | Filter/select many flights on web/mobile; change role/PF/PM/rules/aircraft, recalc night, convert codes, +/- event counts, fill/clear times, remove duplicates, suppress warnings and delete. | High-risk edits require exact affected set, field deltas, owner/CAS and review; no bulk auto-credit, hard delete/merge or reference rewrite. |
| [adjust-values](https://www.flylog.io/help/adjust-values) | Edit time section to override duty/Block/role/night/instrument/relief/FSTD; night recalc available. | Existing W008 manual/current/calculated separation; no overwrite, no generic total substitution. |
| [calendar](https://www.flylog.io/help/calendar) | Month/week/day and tap flight detail. | Existing period query, no new navigation decision. |
| [contacts](https://www.flylog.io/help/contacts) | Imported crew names, optional crew code dedup; linked user can share flights/sign/messages, contact email notification; public directory. | Minimal private local crew associations; no staff ID, social graph, public directory or cross-owner automatic transfer. |
| [simulator-time](https://www.flylog.io/help/simulator-time) | Create simulator in fleet, select in flight form; device/date/session/instructor and remarks; independent FSTD totals; manual Block can be added if desired. | Separate SimulatorRecord; reject arbitrary Flight Block for FSTD; qualification claims not independently verified. |

## Compliance (5)

| Official article URL | Documented workflow or restriction | Independent disposition / gap |
|---|---|---|
| [monitoring-ftl-recency](https://www.flylog.io/help/monitoring-ftl-recency) | Authority and Skill Rating dates drive IR recency; combined totals, limit and filters; separate accounts suggested for glider/powered mix. | Separate descriptive query and rule engine; authority version and complete evidence; no second-account requirement. |
| [error-detection](https://www.flylog.io/help/error-detection) | Duplicate/overlap/missing role/role sum/sim mismatch warnings advisory; affected records list; individual/batch suppression and restore. | Rule/revision-specific review instead of blanket suppress; not all overlaps or missing values errors; hard invalid unaffected. |
| [logbook-integrity](https://www.flylog.io/help/logbook-integrity) | Optional lock 24h after creation, support-only disable; create/edit history timestamp old/new values, day/moment-wide revert, PDF all/range; signed record unlock removes signature, revert does not reinstate it. Deletion/history completeness not stated. | Separate anomaly review, immutable history, signed-revision protection, admin lock, restore and audit export. No irreversible 24h lock or global rollback; legal sufficiency unverified. |
| [digital-signatures](https://www.flylog.io/help/digital-signatures) | Personal reusable page signature, on-screen/upload record signature, remote link without account, signer reviews details; PNG suggested <1MB; many signatures increase PDF cost. | Defer signature authority, digest/version binding, privacy, identity, revocation and link expiry; distinguish image from cryptographic signature and legal acceptance. |
| [certificate-ratings](https://www.flylog.io/help/certificate-ratings) | Certificate type/details and expiry reminders by email/app, IR rating dates needed. | Later private qualification store; no currency inference solely from expiry. |

## Export/report (3)

| Official article URL | Documented workflow or restriction | Independent disposition / gap |
|---|---|---|
| [logbook-export](https://www.flylog.io/help/logbook-export) | Authority/format picker, date range/timezone, filters, rows/page, cover/certificates/page numbering/signature/route remarks, manual page break on export; deprecated variants. | Own output layout; distinguish temporary projection from canonical page boundaries and period/previous totals; explicit signature selection. |
| [share-cv](https://www.flylog.io/help/share-cv) | Opt-in public CV link, pilot directory, jobs, rankings; CSV totals or CV template. | Defer social/public identity; local private experience report. |
| [data-backup](https://www.flylog.io/help/data-backup) | Continuous cloud backup, user-download spreadsheet containing all flights; CSV remains after expiration, other reports restricted. Does not establish whole database recovery coverage. | Separate typed export vs recoverable .lbk; verify saved bytes and restore. No unsupported recovery claim. |

## Maps/navigation (5)

| Official article URL | Documented workflow or restriction | Independent disposition / gap |
|---|---|---|
| [maps](https://www.flylog.io/help/maps) | Map layers/weather/NOTAM/traffic and charts; preload area for offline map. | Out of core scope; cached map not offline ledger proof. |
| [route-planning](https://www.flylog.io/help/route-planning) | Mobile long press/web right click waypoint or search. | Not personal logbook scope. |
| [flight-recording](https://www.flylog.io/help/flight-recording) | GPS recording captures route/time/landings, locally held and auto sync; foreground advised or persistent location permission. | No automatic background GPS/landing credit in V1; offline recording does not prove offline search/scan. |
| [radio-frequencies](https://www.flylog.io/help/radio-frequencies) | Nearby frequencies through map/radio. | Out of scope. |
| [virtual-radar](https://www.flylog.io/help/virtual-radar) | Terrain/elevation overlay and direction projection. | Out of scope; not operational decision support. |

## Account/billing (7)

| Official article URL | Documented workflow or restriction | Independent disposition / gap |
|---|---|---|
| [subscription](https://www.flylog.io/help/subscription) | One account entitlement across platforms, direct/store different management; upgrade immediate, downgrade period end, no conversion; 12 months data retention after cancellation, only CSV export after expiry; deletion doesn't cancel billing. | Data safety independent of pricing candidate, authoritative entitlement, explicit data/export/deletion outcomes. No price/policy adopted. |
| [in-app-vs-direct-subscription](https://www.flylog.io/help/in-app-vs-direct-subscription) | Direct vs store channel, referral eligibility; switching workflow says subscribe then cancel prior, overlap/double billing risk; FAQ recommends wait. | Do not copy contradictory channel instructions; disclose overlap and exact provider. |
| [billing](https://www.flylog.io/help/billing) | Renewal, payment failure restricts access, provider-specific invoices, changes affect future invoices. | Separate payment state from local ledger ownership/recovery. |
| [reset-password](https://www.flylog.io/help/reset-password) | Email reset flow, social sign-in no separate app password; same method/account to avoid empty duplicate. | Existing provider-specific recovery and no guessed account linkage. |
| [delete-account](https://www.flylog.io/help/delete-account) | Cancel subscription separately, export first; active system removal immediately, limited backup recovery up to 14 days not guaranteed, then purge. | Existing W030 explicit destructive operation/receipt and provider boundaries; do not adopt retention by analogy. |
| [referral-program](https://www.flylog.io/help/referral-program) | Direct active paid annual subscription, annual invitee, non-stackable offers; credits in billing currency, anti-abuse. | Commercial research only; no scope decision. |
| [faqs](https://www.flylog.io/help/faqs) | 50-flight trial, same login, expiry restrictions, 12mo retention then deletion, CSV exception in other article, migration assistance separate. | Reconcile help inconsistency: normal access restricted; CSV availability specifically documented elsewhere; exact expiry/retention trigger uncertain. |

## Contradictions and follow-up
- The file-import overview names Excel and general CSV/TXT, but the specific user-template workflow requires CSV. Source-specific format rather than generalized Excel support.
- General PDF import discouraged, named AIMS PDF support described; no contradiction if adapter-specific. No CrewConnex live feed details verified.
- Flight lock settings calls feature irreversible; detailed article says support can disable. Treat normal user undo unavailable; exact admin policy unknown.
- Account FAQ describes restricted view/use after expiry; Backup/Subscription explicitly mention CSV-only export; exact account UI/runtime and retention clock after cancellation versus expiry not verified.
- Subscription switch guidance differs between articles; overlap can double charge. No adoption.
- Simulator separation described alongside manual Block addition option; LogMate record-kind semantics not changed. Vendor regulatory descriptions are not authority verification.
