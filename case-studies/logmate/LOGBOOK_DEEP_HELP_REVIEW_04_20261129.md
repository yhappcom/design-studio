# LogMate — Deep Help Corpus Review 04
2026-11-29 | CASE-STUDY ADVICE / NOT PRODUCT APPROVAL

## Authority and scope
Continue [tranche 03](LOGBOOK_DEEP_HELP_REVIEW_03_20261129.md). Emphasis on integrated EFB logbook UX and separate airline duty workflow at owner request. Current read-only product MASTER blob 417494362b8022ce8c27ade3179e86a6d705a2f1 checked against source admission, manual priority, typed fields, official page/checkpoint, Home three slots and local-first contracts. 26 listed logbook support articles, three separately indexed AI support articles, and 15 airline-duty documentation pages with body passages reviewed; 61 visible logbook article links counted in eight visible subgroups, not exhaustive (collapsed further-section navigation). Separate Feb 2026 v18.1 guide text passages, printed pages 11–215, chapter map and change history reviewed selectively, not all pages. Current guide link and rendered-page requests blocked by size; older guide screenshot also failed. Airline-duty PDF size blocked, no PDF content inspected. External evidence URLs and identities in market research only, no copied visuals, terms, schema, code, templates, legal or operational conclusions. No product changes, no new Work/automation or Figma edits.

## Findings
| ID | Evidence-derived finding | LogMate decision |
|---|---|---|
| H49 | Tablet navigation and detail coexist, phone uses sequential navigation; list preview has total/count, pending review section hidden when empty | Independent adaptive list/detail candidate for Overview, Search, import review. Preserve View Logbook paper geometry, Home three-slot policy, existing nav. Selection, query and scroll survive narrow reflow/back. |
| H50 | New/return/next-leg actions reuse previous aircraft/arrival/date context, with suggested values applied via explicit field action; normal entry autosave | Explicit editable draft suggestions only, no copied clocks/credit/identity. Keep approved Save/dirty exit/failed save and canonical commit semantics. |
| H51 | Track-recording draft OUT/OFF/ON/IN include heuristic movement/takeoff/estimated gate timestamps; multiple source triggers create two drafts | Treat estimated/observed/recorded separately, no conversion to actual by inference; merge/associate staged observations only with verified identity, not independent CREATE. |
| H52 | Draft/review items excluded from totals/currency; per-source auto-creation configurable, manual transfer guide contradictory | All external candidates use existing review authority regardless of entry channel; explicit Save; no source-specific bypass or automatic row creation. |
| H53 | Free-text terms broaden search while structured filter requirements intersect; scoped count and total; crew name/role and airport direction | Propose typed filters with explicit match behavior; same result snapshot for rows/count/aggregate, no label-only identity; scope-preserving Back. Search runtime remains OPEN. |
| H54 | Same-day order from date/OUT/duty/creation; imported rows without clocks have unspecified order | Preserve existing canonical placement/anchors and source order evidence; editing time not arbitrary reordering; no inferred flight order. |
| H55 | Global Total can use meters, Block, Air, Duty; mobile computes, web guide says clocks do not auto-compute | Independent recorded Block/Actual and future Duty; same approved shared calculation/provenance on all supported platforms. No generic Total approval. |
| H56 | Collapsible sections, hide/show without delete, seven custom kinds with immutable type; web/mobile configure differences | Retain approved Text/Duration/Count and stable field identity; optional collapsed section and valued-field reveal candidate, no new type or layout approval. |
| H57 | Record-kind classification depends on equipment profile; simulator guide warns manually entering flight totals contaminates experience; some aircraft configurations cloned with tail suffix | Independent SimulatorRecord/FSTD and observed reference identity/version; prevent scope-mismatched fields by validation, no invented registration or user burden. |
| H58 | Custom currency tracks fixed/moving interval and multiple condition types; detail shows qualifying, excluded and missing-data evidence; remove summary does not alter facts | Future rule engine with explicit evidence and unknown state; no copied thresholds/authorization. Descriptive queries use same explainability where needed. |
| H59 | Certificate/rating hierarchy, instructor signing requests and acceptance, signed revision locked and signature removed to edit; web creation limitations | Future credential and endorsement work requires signer identity, consent, revision binding, invalidation/re-sign and independent legal/security review; no adopted signature. |
| H60 | Region changes presentation without deleting data; one region active; PDF comment inclusion statements differ by surface | Independent data and projection; preview disclosure, no silent inclusion of private note, verify format scope; no regulatory default by analogy. |
| H61 | CSV export excludes multiple artifact types; repeat import appends duplicates; guide suggests erase before reimport | Reject destructive pre-clear; typed interchange with explicit missing coverage, source replay review, verified backup and staged restore. |
| H62 | Existing record access/export continues after subscription expiry while new entry/import/custom/currency creation restricted | Candidate data ownership policy, no commercial approval; never imply provider capability or bypass authentication. |
| H63 | 2026 AI integration can retrieve approved/draft data and create drafts; cannot delete logbook data | Future authorized read and draft-only interface separate from actual canonical write and rule evaluation; deterministic aggregates, no AI-generated legal claim or credentials. |
| H64 | Airline dashboard changes widget set by duty phase, manual override; inline local/UTC editor, missing-data crosscheck limited to one year, partially flown trip replacement unsupported in dated guide | Candidate future contextual next-flight and review list; explicit source coverage, manual display override and actual state distinct; protect actual legs from changed planned trips; no duty/credit inference or current defect claim. |

## Application detail
Tablet layout: consider wide master/detail only for query/review surfaces. Mobile sequential, Tablet narrow/portrait and managed PWA adapt at measured available width, not platform-name alone. Do not permanently consume dense paper ledger width. Single selected stable record; focus restoration and independent list/detail scroll; preserve pending edits according to existing contract when selection changes, no stale async result. Existing Home layout not reopened.

Input assistance: optional field-level suggestion adjacent to eligible value; show source, current/derived candidate and user action, explicit zero and absent distinct; invalid ranges blocked by existing rules. No percentage-derived Night/Instrument, PF→personal count or PIC/SIC. Use same shared approved calculation native/PWA, no web-only missing derivation or covert default total calculation. Drafts and source review exclude aggregate/checkpoint until authorized commit. Continuation after midnight review date and identity, never +1 flight number. 

Search and evidence: separate semantic scope/interval from text and typed facets; proposed OR within selected same facet, AND across different facets, chosen explicit behavior for free text (not approved default). Count/eligible aggregate and record list must use same immutable query snapshot, exclude planned/draft and unsupported FSTD/field scope. Include source and rule version for future qualifying/excluded/unknown list; show exact reason and missing evidence. No regulatory color-only status, no date limits copied.

Future qualification: certificate, rating and evidence event relationships separate from user profile, Flight data and presentation; instructor request/decline/approve/revoke is not record Save; signed current revision invalidated by material edits, never automatically restored by value reversal. Personal comments and output privacy must be verified per output. Existing product history and authority preserved. No new qualification schema or legal acceptance.

Airline-specific: phase-based dashboard research only. Keep currently planned/actual month distinction and current Home scope. When schedule refresh touches partly flown sequence, preserve actual Flight, stage planned changed future events separately; do not require whole trip replace, user locking or manual sync first. Duty, augmented status, report/release, commute and forecast require separately verified authority and explicit evidence; do not use pilot count or default role alone. Missing data review must specify lookback, not imply whole-history correctness. No copied regulatory rule, payroll or dispatch implementation.

## Proposed checks (NOT RUN)
DH49 list/detail reflow, keyboard/AT, narrow PWA, selection and return state.
DH50 continuation after midnight/crew change, no copied actuals/counts or prior evidence.
DH51 track estimates vs actual gate clocks, duplicate auto candidates, no silent overwrite.
DH52 draft review, repeat/replay, cancel, partial source failure and exact commit receipt.
DH53 facet intersections/alternatives and matching count/typed totals, query A→B race.
DH54 same-date records without clocks, edit actual clock, no implicit placement change.
DH55 independent Block/Actual and invalid span, manual priority and native/PWA parity.
DH56 hide/reveal explicit 0 and nonempty, immutable Custom kind/ID, no aggregate change.
DH57 FSTD represented aircraft vs flight role, repeated registration, historical observations intact.
DH58 future rule qualifying/excluded/unknown cases, missing metadata and version; no unverified compliance.
DH59 sign/request/decline/change/reversal, no false current signature.
DH60 region/report projection, private fields excluded unless approved, exact output scope.
DH61 partial export coverage/reimport/replay, no destructive prerequisite, verified restore.
DH62 entitlement state changes and available local actions, protect data and owner fences.
DH63 optional AI read/draft authorization, malicious/ambiguous source input, no direct ledger write.
DH64 schedule update mid-trip and offline actual pending, scope-limited integrity warning, no actual mutation.
No product, synthetic, device, screenshot, legal or human validation PASS claimed.

## RELATED DOMAIN CHECK
AGENTS, global/five specialist status, research index, Interaction README, application evidence map, prior deep review and current MASTER retrieved; reused existing peer gates rather than renewed static studies. Type T090: fixed operational numeric axes and Unicode, actual resolved fonts. Color C121: pending/estimated/confirmed/unknown text+symbol and rendered contrast. Layout/Interaction I108/L112: adaptive master/detail focus and state restoration, manual action consequence. Web W121: exact installed managed EFB offline and real input behavior; browser does not imply feature parity. Content CD127: source/current/proposed, saved/pending/synced, qualifying/excluded/unknown. No screen copy or visual approval.
## HANDOFFS
Apply advice against existing W008, W010/011, W016–018, W024–027, W038–043, W044, W035 and existing scanner research. No Work start or sequence change. Next deepen remaining EFB logbook help, current guide and real UI where permitted; complete remaining airline-duty child documentation, then two other products. Previous research corpus count now 220+44=264 accessed article/manual web pages, includes selected body passages; does not imply full body or exact runtime review. PDF not counted. Primary-reference targeted study still not exhaustive.
