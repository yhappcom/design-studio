# LogMate — Deep Help Corpus Review 05
2026-11-29 | CASE-STUDY ADVICE / NOT PRODUCT APPROVAL

## Scope and authority
Continuation of [tranche 04](LOGBOOK_DEEP_HELP_REVIEW_04_20261129.md), prioritizing integrated EFB logbook. Reconciled six visible help subsections and two nested report sections, 61 indexed articles, 26 previously reviewed + 35 new distinct bodies. Three earlier AI articles separate. All new articles returned body passages, some lengthy texts selectively inspected. Three official article screenshots directly inspected (tablet report selection, web report preview, web aircraft missing-metadata warning). Current and versioned guide PDF retry blocked by size; no new guide page review; linked sample CSV unsupported by web retrieval and not inspected. Evidence identities and exact sources are in external market research only. No copied design, code, proprietary terminology, screenshots or rules. Product MASTER main blob 417494362b8022ce8c27ade3179e86a6d705a2f1 reread selectively; current approved contracts prevail. No new Work IDs, approval, product/Figma/automation edits or runtime test. Airline-duty documentation remains partial from tranche 04; not extended here.

## 1. Additional findings
| ID | Finding | Independent design disposition |
|---|---|---|
| H65 | Ground training may be recorded using a normal entry with no aircraft, route or flight time. | Keep Flight and Simulator record kinds; future ground training distinct, do not construct empty FlightRecord. |
| H66 | Aircraft properties drive specialized experience totals; Type Code, Make and Model have separate meaning. | W011/040 verified reference identity and effective history; no equivalence between designator and rating, no inferred role or credit. Missing reference data is not necessarily invalid Flight. |
| H67 | A visible aircraft-list warning and detail-header warning indicate missing classification information that affects reporting. | Candidate: show affected item and exact missing semantic evidence, distinguish record validity vs report eligibility. Text/symbol not color alone; no blocking unrelated save or invented metadata. |
| H68 | Report navigation has title + purpose, web report selector beside preview, date scope and print/download actions. | Independent report picker/preview proposal, use existing product nav and paper ledger. Wide layout selection + preview; narrow sequential. Keep date range and inclusion scope visible; avoid duplicate navigation. |
| H69 | Spreadsheet migration has separate aircraft and flight sections linked by registration, and may require manual column matching. | Typed two-table import adapter candidate; stable IDs, duplicate/reference conflict review, preserve raw observations and explicit mapping. Do not assume unique historical registration. |
| H70 | Source-specific migration warnings can be nonblocking while omitting values; aircraft details may be repaired after import. | Distinguish unsupported column, missing optional evidence, invalid record and ambiguous source. Show affected field/row and count; never silently omit important source data or claim complete conversion. |
| H71 | Some legacy backup extensions cannot be directly imported; conversion to CSV suggested. | Explicit compatibility and coverage, no equivalence of interchange and complete recovery. Preserve original file and staged restore. |
| H72 | Whole-account erase in import UI removes more than Flight entries; export suggested as safeguard. | Do not position destructive reset as routine reimport. Approved owner/generation, last-good verification, clear scope and separate confirmation. Current user delete policy unchanged. |
| H73 | Local/remote endorsement workflows are separate from accepted logbook record; non-subscriber may receive PDF artifact. | Future request, signer, recipient, accept/decline, receipt and artifact delivery distinct; verify identity and authority. No signature law claim. |
| H74 | Signed flight facts/instructor comments locked while personal comments/custom fields editable. | Future explicit signed-field scope, revision binding, material-change invalidation, no assumption whole record signed or that reverting restores signature. |
| H75 | Qualification tags determine report/currency contribution, while enabling a summary is separate. | Future verified structured event association and evidence source, not arbitrary remark or custom text label. Display preference never modifies record facts or eligibility. |
| H76 | Jurisdiction-specific qualification reports use different record criteria; older FAQ does not cover later regional features. | Authority/version/effective date and scope, distinguish descriptive experience from rule result; unknown when insufficient evidence. No numerical rules transferred. |
| H77 | Cross-country time can be recorded separately from distance-based qualification. | Preserve independent recorded duration and observed route facts, do not derive regulatory credit from straight-line distance or route string alone. |
| H78 | Some training reports require single multi-airport entry, with approach diversity and instructor/solo distinction. | Preserve one actual leg per record. Future training event may link multiple stable sectors, verified roles and approach evidence; no merge or fabrication for report eligibility. |
| H79 | Some qualification projections credit simulator time by equipment type and training scope without equating it to actual flight. | Independent FSTD, conditional credited projection only under separately verified rule; no addition to canonical flight Block. |
| H80 | Print report pages or share standalone PDF via native system; auto-export may email CSV/PDF periodically. | Direct explicit save/share candidate, scoped output and privacy preview, no hidden gesture dependency. Delivery/request != verified persistence; no automatic email policy. |

## 2. Practical UI transfer
### Reports and aircraft reference
Wide report surface: selection list with concise purpose, independent preview canvas, stable date/scope controls and explicit final action. Narrow surface: report selection then preview; Back restores selection and scope, not a second navigation system. Paper ledger page policy and official totals remain authoritative; report filters and temporary paper/layout choices must not alter canonical pages. Separate report/Export/.lbk Backup; state generated vs saved externally and unsupported print/share paths. No actual visual design approval.
Aircraft reference review: show unresolved metadata at relevant list item and detail. State what is missing, why a specific scoped aggregate/report cannot be computed and how to verify; avoid red/error styling for legitimate optional blank. No new qualification requirement in basic Add Flight. Keep recorded aircraft type and original identifiers; reference suggestions do not rewrite historical facts. W040 classification mapping remains unverified.
### Import review
Expose source profile, covered dates, read rows, candidate records, mapping issues, unresolved reference metadata, selected eligible records and held records distinctly. Preserve missing vs zero and unknown fields. A warning that would lose material information requires explicit review and approved field/source policy, not blanket permission to import. Avoid destructive reset before reimport, and do not claim export fully restores unsupported attachments/signatures. Keep same-source replay distinct from independent canonical CREATE, separate source candidates and actual records.
### Qualification and training — future only
A possible rule output includes selected rule identity/version/jurisdiction, exact evaluated interval, eligible record identities, exclusion reasons, missing evidence, computed result and as-of date. This is a conceptual separation, not new schema. No regulatory or operational approval. Future linked training event can relate several actual sectors and FSTD sessions without duplicating their recorded duration, subject to separately approved rule scope. Raw actual duration and credited qualification quantity remain distinct. Verified event and instructor roles, signed field scope, author identity and record revision require independent review; no copying regulatory thresholds, role shortcuts or legal endorsements. Avoid a universal current/compliant badge if evidence is incomplete.

## 3. Proposed checks (NOT RUN)
DH65 ground-only candidate excluded from Flight/FSTD unless approved kind semantics.
DH66 same type designator and multiple rating/model identities, no silent historical rewrite.
DH67 unresolved aircraft metadata, optional blank vs blocking field, scoped report eligibility, text+icon with accessible reason.
DH68 report scope selection/preview/reflow/back, export does not change canonical page anchors.
DH69 reused tail and two-table mapping, unknown reference and conflicting source versions.
DH70 unrecognized column with material values vs optional missing values; explicit held/eligible counts and review, no silent omission.
DH71 unsupported backup vs CSV migration and incomplete coverage, no false restore claim.
DH72 cancelled reset/restore, pending changes and last-good backup, UID/generation checks.
DH73 future endorsement request, wrong recipient, decline and offline receipt, no auto acceptance.
DH74 signed vs unsigned fields, revision invalidation and no restoration by reversal.
DH75 selected display summary vs actual event evidence, no eligibility change from hide/show.
DH76 jurisdiction and version mismatch, date scope/unknown evidence, no compliance assertion.
DH77 recorded XC vs route-derived distance, avoid inference and unverified credit.
DH78 linked multi-sector training context without merging or double-counting actual FlightRecords.
DH79 simulator equipment class/represented aircraft vs actual duration and future credited projection.
DH80 generated PDF vs share requested/cancelled/provider fail/verified save, no disclosure without consent.
No synthetic or product test execution; visual evidence is dated vendor help images only.

## RELATED DOMAIN CHECK
AGENTS, global/five specialist status, research and Interaction indexes, previous synthesis and product MASTER checked; reused existing T090 numeric axes and print font evidence, C121 non-color state semantics, I108/L112 narrow/wide focus/return and explicit action outcomes, W121 installed managed PWA offline/file picker and actual runtime evidence, CD127 precise state/authority/coverage wording. No repeated static candidate portfolio study, no new Figma or human/AT evidence.
## HANDOFFS
Existing Work W010/011/040 reference and classification, W016–018 import, W024/025 search, W026/027 output, W038/039 descriptive statistics, W013–015/044 recovery and integrity. Owner approval separately for new training/qualification/signature ideas. Current Home and View Logbook contracts preserved. Continue remaining airline-duty help, then other two products; primary reference remains targeted. Integrated EFB indexed help coverage is complete only for visible index, not whole manual, hidden support, video or actual runtime. Cumulative deep track 264+35=299 accessed web documents, excludes PDFs and screenshots. No changes to product/Figma/automation.
