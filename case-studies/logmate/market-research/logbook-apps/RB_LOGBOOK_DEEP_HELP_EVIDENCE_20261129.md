# RB Pilot Logbook — official help deep evidence
2026-11-29 | Market provenance only; not product specifications.

## Coverage
Official category https://rosterbuster.zendesk.com/hc/en-us/categories/360002316159-RB-Pilot-Logbook: six sections, 51 distinct articles (6+23+9+6+4+3), all 51 nonempty article bodies accessed. Detailed text review focused on workflows and limitations; long schema re-opened for tail/count, some other long bodies excerpted. Embedded images, videos, downloadable XLS/XLSX/PDF examples and actual app state not inspected; no private account or file access. Many articles dated 2020–2023; vendor statements not proof of current runtime. User comments anecdotal. Exact article links use verified article IDs. Source wording paraphrased; do not transfer proprietary schema, copy or visuals.

## Setup (6)
| Official article | Documented behavior | Independent disposition |
|---|---|---|
| [Product overview](https://rosterbuster.zendesk.com/hc/en-us/articles/360011335820) | Manual/now/roster/ACARS/migration, offline local entry/cloud sync, expiry and career statistics advertised. | Marketing overview not proof of per-task offline or regulation. |
| [Account](https://rosterbuster.zendesk.com/hc/en-us/articles/360011330720) | Shared account with roster app, email/name/password then preferences. | UID-based auth, no shared email identity assumption. |
| [Dashboard](https://rosterbuster.zendesk.com/hc/en-us/articles/360011833259) | Period and limit graph settings persist across devices; graph or career map; counts; selected filters pinned. | Keep 3-slot Home and separate Activity; optional query preferences later. |
| [Recovery](https://rosterbuster.zendesk.com/hc/en-us/articles/360011456059) | Password reset via roster website; valid email needed. | Provider-specific recovery, no local deletion. |
| [Settings](https://rosterbuster.zendesk.com/hc/en-us/articles/360011726580) | License/job affects aircraft autofill, default self PIC/SIC, total Block or air time, relief include/exclude, UTC default, formatting, optional clock sections, crew sorting, theme, pay. | No inferred role/credit, semantic separation of Block/Actual, independent display and record identity. |
| [Flight Data Guide](https://rosterbuster.zendesk.com/hc/en-us/articles/14128950558738) | 109 documented field rows excluding header; date ISO, clock HH:mm, minutes durations, duty, OOOI, PF boolean, event counts, multiple fixed crew slots incl contact and employee IDs, 10 notes/optional/approaches. OFF/ON described as off/on-block and night landing described as takeoffs; out-of-base labeled duration while settings describes property. | Treat documentation conflicts as unresolved, verify actual source sample; use typed stable fields, minimal crew data, no guessed semantics or fixed repeated-slot schema. |

## Import and export (23)
| Official article | Documented behavior | Independent disposition |
|---|---|---|
| [Roster connection](https://rosterbuster.zendesk.com/hc/en-us/articles/12328993629330) | Automatic adds flights within next 2h; manual date range; both possible. | Planned-only separate store; no time-window automatic actual creation. |
| [Third-party API](https://rosterbuster.zendesk.com/hc/en-us/articles/13268454212370) | Direct transfer to logbook and roster updates advertised; CAE eFlight Manager first integration; no endpoint/schema/auth docs in article. | Partner API feasibility only, no inferred public API. |
| [Paper migration](https://rosterbuster.zendesk.com/hc/en-us/articles/4415819050770) | Prior totals or external paid transcription partner, not native handwriting OCR. | Existing baseline and optional independent OCR research. |
| [Other logbooks](https://rosterbuster.zendesk.com/hc/en-us/articles/360011456119) | Select source; UTC and HH:mm requested; optional destructive clear, then aircraft and flight imports; mapping and previews; separate files or shared file. | No pre-import clear; atomic staged review, preserve UID, original files and absent/zero. |
| [LogTen iPad](https://rosterbuster.zendesk.com/hc/en-us/articles/360012915519) | UTC, 24h device format, aircraft and tab-separated flight export separately; dynamic export discouraged. | Versioned two-table source mapping; do not require user to change system clock. |
| [LogTen iPhone](https://rosterbuster.zendesk.com/hc/en-us/articles/360012915499) | Same two exports, UTC and device 24h. | Same profile; platform-specific acquisition instructions. |
| [LogTen desktop](https://rosterbuster.zendesk.com/hc/en-us/articles/360011882240) | File export aircraft and tab-separated flights, transfer to device. | Same two-table profile and full column coverage check. |
| [MCC migration](https://rosterbuster.zendesk.com/hc/en-us/articles/360012747659) | Query selection/all, CSV older or Excel after CSV option removed, same file aircraft and flights. | Profile version detection; preserve chosen coverage. |
| [CrewLounge migration](https://rosterbuster.zendesk.com/hc/en-us/articles/360012796179) | Query export CSV, UTC, same file for aircraft/flights. | Versioned profile, reference mapping review. |
| [Safelog migration](https://rosterbuster.zendesk.com/hc/en-us/articles/360014037159) | Web export combined aircraft/flights CSV; text qualifier needed for remarks delimiter. | Quoted delimiters/newlines, Unicode and parse errors; no silent row shift. |
| [ForeFlight migration](https://rosterbuster.zendesk.com/hc/en-us/articles/360021883479) | CSV contains two tables, user told to split then import separately. | Detect table sections; preserve associations, do not split blindly. |
| [Smart Logbook migration](https://rosterbuster.zendesk.com/hc/en-us/articles/360015522319) | App CSV share; same file aircraft and flights. | Profile-specific sample required. |
| [FlyGo migration](https://rosterbuster.zendesk.com/hc/en-us/articles/360015521200) | User-exported SQLite copy, desktop DB tool exports logbook table CSV. | Authorized user export only; no direct private DB access or unsupported migration claim. |
| [FltCrewiLog migration](https://rosterbuster.zendesk.com/hc/en-us/articles/360016795519) | Trip list export D/M/Y and UTC; three videos linked. | Text guide read, videos not inspected; explicit date basis. |
| [Spreadsheet](https://rosterbuster.zendesk.com/hc/en-us/articles/360013257279) | CSV/XLS/XLSX; Numbers converted to CSV; example flight 1.9 and people 1.0 workbooks; template mapping. | Examples identified not downloaded; inspect authorized schemas later, avoid address book collection. |
| [CommOrg](https://rosterbuster.zendesk.com/hc/en-us/articles/360022044139) | Separate files by duty; flight and simulator supported, others then planned; corrupted SYLK-like CSV re-save suggested; PDF attached. | Separate record kinds, no assumption other duties supported; PDF not opened; quarantine malformed rows. |
| [Emirates Excel](https://rosterbuster.zendesk.com/hc/en-us/articles/13425159308946) | Airline profile selection, fields date/type/flight/reg/route, ATD/ATA, Block, Stick, T/O-L/D, SDC, crew. | Named adapter candidate only, verify semantics of Stick/SDC/ATD/ATA with real sample, no generic mapping. |
| [Ryanair EFB mail](https://rosterbuster.zendesk.com/hc/en-us/articles/360016224680) | Sender account or alternate sender matching, forwarded email server processing; employer forwarding restrictions noted. | No bypass or forwarding of employer data; only authorized transfer, privacy and receipt checks. |
| [UPS Excel](https://rosterbuster.zendesk.com/hc/en-us/articles/360016554599) | Flight time printout, top personal info row may require removal. | Recognize preamble without exposing personal data; preserve raw source; no manual row deletion dependency. |
| [Corrupt file](https://rosterbuster.zendesk.com/hc/en-us/articles/360014990960) | Unquoted delimiter in remarks breaks row; importer blocks; spreadsheet and remove offending rows suggested. | Reject shifted columns, report exact row and preserve original; never silently delete. |
| [Prior experience](https://rosterbuster.zendesk.com/hc/en-us/articles/360011982840) | Editable overall/category/type totals add to records and reports, 13 listed categories; no cutoff detail. | Existing baseline exactly once, allocation and overlap review; not fabricated historical flights. |
| [Consumer flight simulator](https://rosterbuster.zendesk.com/hc/en-us/articles/360020493380) | Third-party simulated-flight tracker exports CSV. | Not approved FSTD evidence; no flight or training credit inference. |
| [Backup](https://rosterbuster.zendesk.com/hc/en-us/articles/4404656795410) | JSON export raw data not reimportable; CSV reimport suggested; cloud main data. | Separate interchange and recoverable backup; actual full coverage unknown. |

## Flight entry (9)
| Official article | Documented behavior | Independent disposition |
|---|---|---|
| [Add flight](https://rosterbuster.zendesk.com/hc/en-us/articles/360011456079) | Date/reg/route/Block required; optional duty/scheduled/flight times, numeric entry, UTC default, auto durations, PF fills counts, relief fractions, aircraft autofill, other fields; first/last duty linked within 16h stated. | Manual-first, explicit day offsets and personal counts, preserve manual; no automatic credit or fixed duty threshold. |
| [Customize](https://rosterbuster.zendesk.com/hc/en-us/articles/360013089300) | Section defaults plus one-record expand, nonempty hidden fields remain visible; custom text/numeric/time/yes-no name/type edit. | Propose reveal valued hidden entry fields; stable immutable kinds, no unsafe type change or new bool. |
| [ACARS](https://rosterbuster.zendesk.com/hc/en-us/articles/360011335020) | Camera/gallery, date/airports/OOOI, internet required in dated guide, image attached and incoming photos analyzed by model; review before import. | On-device temporary acquisition, source/sector/time basis and explicit review, no retention/training default; latest availability unknown. |
| [Duty](https://rosterbuster.zendesk.com/hc/en-us/articles/360012043220) | First start/last end, last within 17h; profile offsets applied on explicit action from scheduled OUT and actual IN. | Conflict with add-flight 16h; no duty rule adopted; observed vs suggested start/end. |
| [Multi-pilot](https://rosterbuster.zendesk.com/hc/en-us/articles/360011865339) | Aircraft type flag determines report attribution, no per-flight duration. | Do not equate certification with actual operation; keep independent logged value. |
| [Simulator](https://rosterbuster.zendesk.com/hc/en-us/articles/360011759260) | Type-based Block included in total or separate simulator duration; duty type alone does not control attribution. | Independent SimulatorRecord/FSTD; no mixing or generic total override. |
| [Autofill](https://rosterbuster.zendesk.com/hc/en-us/articles/360011335340) | Per-type defaults based on license/job, per-field explicit fill. | New-draft-only proposal, no PF or instrument inference. |
| [List colors](https://rosterbuster.zendesk.com/hc/en-us/articles/360012121040) | Alternating date color; incomplete records no color. | Explicit status and text, no color-only or forced optional completeness. |
| [Decimal totals](https://rosterbuster.zendesk.com/hc/en-us/articles/4846356820114) | Rounds each flight to tenths before summing for display alignment, may differ hours across career. | Reject rounded-row authority, preserve integer-minute checkpoint. |

## Filters and reports (6)
| Official article | Documented behavior | Independent disposition |
|---|---|---|
| [Print](https://rosterbuster.zendesk.com/hc/en-us/articles/360014298699) | Logbook/experience options, date range and A4/Letter; full report then print subset suggested for overall context. | Separate canonical page chain and filtered report; preserve scope and carry-in. |
| [Missing report](https://rosterbuster.zendesk.com/hc/en-us/articles/360015766059) | Submit example/request; demand-based new formats. | Research selected authoritative profiles, not count parity. |
| [PICUS print](https://rosterbuster.zendesk.com/hc/en-us/articles/360015740280) | Vendor EASA projection includes PICUS in PIC and endorsement remarks; other reports differ. | Preserve separate semantics, verify authority before any projection. Linked PDF not analyzed. |
| [Preset limits](https://rosterbuster.zendesk.com/hc/en-us/articles/360014298599) | EASA/FAR/TCCA presets editable, re-add defaults, pin filter to dashboard. | No copied limits; versioned rules only after verification. |
| [Filter query](https://rosterbuster.zendesk.com/hc/en-us/articles/360011763980) | SQL-like metric, conditions, max and notifications; multiple where clauses. | Typed query builder candidate, no raw query language or V1 saved filters approval. |
| [Calendar months](https://rosterbuster.zendesk.com/hc/en-us/articles/360017317639) | Distinguishes ordinary months and consecutive calendar months, example calendar-end. | Different date semantics; official rule independently validate, no operational advice. |

## Account/billing (4)
| Official article | Documented behavior | Independent disposition |
|---|---|---|
| [Referral](https://rosterbuster.zendesk.com/hc/en-us/articles/360013798079) | Free-user month premium reward after validated referral; existing premium no extension; v1.8.0+. | Commercial evidence only, no adopted entitlement. |
| [Subscribe](https://rosterbuster.zendesk.com/hc/en-us/articles/360011798140) | Monthly/yearly card/PayPal; auto-renew, web purchase, old guide no IAP. | Dated information, current channel not verified. |
| [Pricing](https://rosterbuster.zendesk.com/hc/en-us/articles/360011335440) | Free and premium, actual price in app; referral trial; cloud/model cost rationale. | No assumed price or pricing decision. |
| [Logout](https://rosterbuster.zendesk.com/hc/en-us/articles/360012151039) | Profile action, remains logged in otherwise; comment mentions server-outage access issue. | Anecdote not measured prevalence; local owner safety across logout/reauth. |

## Support (3)
| Official article | Documented behavior | Independent disposition |
|---|---|---|
| [Troubleshooting](https://rosterbuster.zendesk.com/hc/en-us/articles/4409103800082) | Network/cloud/corruption; export CSV before logout because unsynced data might be lost; lock completed flights to avoid roster overwrite; account connect/reconnect. | Protect pending edits independently of lock/logout/sync order; no CSV-as-full-recovery promise. |
| [Support](https://rosterbuster.zendesk.com/hc/en-us/articles/360011982380) | App/email support, historical user comments indicate entitlement/support/ACARS complaints. | Anecdotes only; current ACARS feature state unverified. |
| [Roadmap](https://rosterbuster.zendesk.com/hc/en-us/articles/360012080139) | Future CAE integrations, regional limits, stats, cloud backup. | Roadmap not shipped functionality. |

## Cross-document conflicts
- Duty linking: general entry guide says 16h; duty-specific guide 17h. No threshold adopted.
- Data Guide counts 110 non-separator table rows including header, hence 109 fields. OFF/ON descriptions conflict with standard OOOI usage; night-landing definition refers to takeoff. Do not copy or assume actual export semantics. Multiple repeated crew, approach and note columns are not evidence of model cardinality.
- Offline general overview is not offline OCR: 2020 ACARS guide explicitly requires network, with photo attachment/model analysis. A later support comment claims removal; anecdote not proof. Current availability/local processing unknown.
- Backup article states JSON cannot be reimported and recommends CSV; support article warns unsynced edits can be lost on logout. No proof full recovery includes settings/revisions/pending operations.
- Roster refresh overwrite risk explicitly documented; user lock workaround not acceptable substitute for source authority.
- Reports/currency statements are vendor interpretations, not independently validated rules. No PDFs opened; no legal or operational reliance.
