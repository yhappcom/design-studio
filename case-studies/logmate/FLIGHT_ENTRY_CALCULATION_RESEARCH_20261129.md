# LogMate — Flight Entry & Calculation Research 01

2026-11-29 | CASE-STUDY APPLICATION / ADVICE / NOT PRODUCT APPROVAL

## Authority and scope
Current product MASTER blob ef8d3bcb3279455ac94605a9f95c03017e90d4ba; calculation-engine-spec blob e6e5850d98c25fac66d9398c31794d6c2a3786a1; common-field-contract blob e10730508bc843eb6a3c9a423adf9c3da909b9d5; ui-contract blob 0acf4bd55424c004ea59deebe8b1275239a81b99. All read from yhappcom/logmate main, read-only. Links: [MASTER](https://github.com/yhappcom/logmate/blob/main/MASTER.md), [Calculation](https://github.com/yhappcom/logmate/blob/main/docs/specs/calculation-engine-spec.md), [Field](https://github.com/yhappcom/logmate/blob/main/docs/specs/common-field-contract.md), [UI](https://github.com/yhappcom/logmate/blob/main/docs/specs/ui-contract.md). Extends [workflow synthesis](FLIGHT_LOGBOOK_WORKFLOW_REQUIREMENTS_20261129.md). Product policy prevails; no new Work ID, production schema, screen, calculation policy or runtime approval.

Research basis: 14 core public guide bodies across entry/calculation, role and field settings, repeated-sector assistance, day/night, relief, simulator, positioning, approach, duty/rest and aircraft lookup. Market evidence is used only for gap discovery; requirements below are independent LogMate proposals, not copied UI or descriptions. Detailed source references remain in research conversation; no claim of independent invention. Latest public release descriptions add capture/lookup ideas but do not verify implementation details. Other guide topics and attached videos/images were not audited in this phase.

## 1. Decision register
| ID | Decision | State |
|---|---|---|
| FE01 | Keep existing compact/expanded Add Flight; required core Date, Flight number, Departure, Arrival, Block per existing UI contract. | CONTRACT |
| FE02 | Preserve six two-input Block/Actual derivations, explicit UTC day offset, exact minute tolerance, invalid range. | CONTRACT; pure core and preview implemented per MASTER |
| FE03 | Keep manual current value above derived comparison; warn again before Save; explicit confirmation permits mismatch but never hard invalid. | CONTRACT |
| FE04 | Design explicit manual/derived transition before persisted auto-fill implementation resumes. | OPEN / proposed below |
| FE05 | Optional new-draft defaults for eligible identity/role context, not actual operational facts. | ADVICE |
| FE06 | Keep recorded Night and Instrument Flight Time independent; no automatic astronomy/Actual replacement. | CONTRACT |
| FE07 | Do not reduce raw Block/Actual for relief; credit calculation separate and versioned, with verified company rules. | CONTRACT boundary; credit rules OPEN |
| FE08 | Do not infer PF/PM, personal takeoff/landing, IFR or actual instrument from role or default alone. | CONTRACT boundary / ADVICE |
| FE09 | Flight and Simulator separate; roster non-flight events not automatically promoted to actual ledger. | CONTRACT boundary |
| FE10 | Structured approach capture as optional candidate; do not invent Known Field/aggregation policy. | ADVICE; scope OPEN |
| FE11 | Aircraft registration lookup can suggest verified type; preserve source/entered registration; resolve conflict explicitly. | ADVICE; classification mapping OPEN |
| FE12 | ACARS image capture and external flight lookup are optional future research only; review provenance and permissions before admission. | ADVICE/DEFERRED |

## 2. Entry UI and state authority
Current source contract: 40 logical px ordinary inputs, 48 counters, >=44 logical px details/add-crew actions; date, flight number, departure, arrival and block core; optional clock details and actual in Expanded Time; hide retains value. No placeholder in time fields. Clock formats HHMM, HH:mm, HH+MM normalize to HH:mm; duration digits / H+MM / H:MM normalize to minimum two-hour digits HH+MM; no seconds. Three-digit clock shorthand not approved. Decimal-hour acceptance is not authorized by current contract. Avoid blanket numeric parser; 0135 as duration means 95 minutes, as clock means 01:35. Blank is absent, explicit zero distinct. Do not change format for design preference without owner approval.

Flow: open authenticated same-owner draft → enter identity and route → record current durations/clock inputs → optionally inspect detail and operations → engine preview → validate → confirm mismatch if applicable → canonical transaction → receipt → actual projection. Cancel/leave semantics follow current 2026-11-22 dirty-exit contract: Keep editing preserves; confirmed Leave discards ordinary unsaved input; durable failed/recovered Draft is not silently deleted. No successful Save claim before durable receipt. Reuse existing CAS/owner/checkpoint/draft semantics.

Proposed information hierarchy: core identity and route, aircraft, time, personal operating/crew data, optional remarks/custom. Not a fixed layout; respect existing Figma and input order. Compact/Expanded is presentation only; no automatic change of configuration or data on toggle. Future field visibility, default profiles, draft persistence, exact wording and adaptive Tablet composition need separate review.

## 3. Calculation interaction candidate
Existing confirmed truth:
- any two of OUT/IN/Block or OFF/ON/Actual derive the missing third; fewer than two cannot infer; three comparable values validate, not overwrite.
- endpoint arithmetic in signed dayOffset minutes relative to Operational Date; no inferred rollover when both explicit clocks conflict; one known endpoint plus duration can derive offset.
- 0 valid; negative or >=1440 individual duration or explicit span hard invalid; 0-minute comparison tolerance.
- no current target overwrite on mismatch; preserve supplied manual value after explicit save reconfirmation. External evidence and calculated preview distinct.
- Night and Instrument Flight Time are recorded independent values; no derivation from Actual/Block/solar. Future solar only separate Day/Night T/O/L/D helper under approved inputs/rules.
- generic Total, raw/credited/FOM and fractional rounding OPEN.

UI state proposals (not new persisted enum):
| State | Presentation and action |
|---|---|
| absent/insufficient | blank; never display 0 as absence; no invented endpoint |
| derived preview | distinct read-only calculated proposal; can review before explicit adoption if approved |
| supplied current | display current value; preserve source linkage and edit authority |
| consistent | no redundant error; current and derived comparison agree |
| mismatch | show entered and computed value + difference; explicit reconfirmation on Save |
| hard invalid | actionable correction; no canonical write, even if confirmed |
| clear manual | proposed distinction: clear current vs explicitly return to calculated mode; final behavior OPEN |
| changed dependencies | recompute preview; never replace supplied current; outdated confirmation invalidated |
| save failure/unknown | preserve draft under existing recovery, never duplicate mutation; typed receipt |

Recommendation: first close interaction contract including clear/delete and explicit adopt-derived actions; then separately decide persistence/regeneration, provenance/versioning and codec/sync impacts. No separate widget-level formula engine. Import uses common relationship but derived endpoint is not raw source. Review candidate must not mutate ledger.

## 4. Repeated-sector assistance candidate
Offer minimal new-draft reuse only where user has repeated tasks. Alternatives: (A) approved per-field preferences; (B) explicitly use prior confirmed sector context; (C) verified schedule candidate. Prefer A/B offline; C only with source and review authority.
| Field | Reuse policy proposal |
|---|---|
| date | suggest current operational date or prior context; visible/editable, never silently roll over |
| carrier | existing convenience default |
| flight number | blank unless verified planned candidate or explicit reuse; no +1 guessing |
| departure | suggest prior arrival for continuation; editable |
| arrival | blank or explicit reverse-route choice |
| aircraft registration/type | suggest prior or validated default; check consistency and actual aircraft change |
| crew | explicit eligible suggestion, not confirmed operating role; no assumed same crew |
| PIC/SIC | new draft role preference only; no automatic entitlement or historical rewrite |
| OUT/OFF/ON/IN, Block, Actual, Night, Inst | blank unless verified candidate/manual input; never copy actual from prior sector |
| PF/PM, T/O/L/D, approach | unset, never inherit actual event counts |
| Remark/custom | clear by default unless separately approved safe preference |
| record IDs, source provenance, revisions | new record lifecycle; never copy identity/evidence |
Test same-day sequence, overnight, aircraft swap, crew swap, cancelled draft, duplicate check, concurrent revision and repeated Save. Time-of-entry action, if considered, must explicitly capture current UTC and dayOffset; not represent scheduled time or prove event occurred.

## 5. Role, credit and night safety
Captain/FO profile can reduce typing but role, crew participant, logged PIC/SIC and PF/PM are distinct. Role changes affect new drafts only, no rewrite of stored history. Directly entering a person/role cannot prove logged credit. Any future auto-fill must be explicit, eligible, non-destructive, visible in review even when corresponding field is hidden, and preserve manual overrides. Opt-in, per-field configuration and future-only application recommended. No blanket PIC+SIC equality assertion across all policies.

Example: actual Block 720 min, illustrative relief 240 min. Raw Block remains 720. 480 min credited quantity may be shown ONLY if verified approved rule actually says so; not a generic subtraction or approved formula. Never propagate relief subtraction to IFR/Night/Instrument automatically. Fractions, rounding, augmented-crew role and credit semantics require separate FOM/authority research.

Day complement may be proposed for a verified same-scope pair, e.g. 120 min Block and 45 min recorded Night → 75 min non-night remainder. If Night absent, unknown rather than all day. A split PIC/SIC or relief leg cannot allocate Night to seats from aggregate Night. Existing MASTER: explicit Night=0 or =Block only supports candidate day/night classifications when personal event exists; partial night alone cannot determine takeoff or landing endpoint. No automatic event counts.

## 6. Record kind and additional information
FlightRecord actual operating leg and SimulatorRecord independent. FSTD counts/time use existing eligible catalog, not raw Block. Positioning, standby and duty observations remain distinct roster candidates; they may affect future duty analysis only under approved model/rules. Duty/FDP/Rest require separate intervals and verified complete history; no leg-count multiplication or regulatory claim. Keep planned/actual separate.

Approach candidate: count, type, runway, airport as structured optional facts; count absent distinct from 0, airport suggestion not proof, no automatic landing or instrument time; multiple attempts may differ. Exact field identity, repeatable structure, scope, credit and currency rules OPEN. Existing Known Field catalog owns all currently supported eligibility; do not add a hard-coded field list or auto-generate a generic total.

Aircraft identity: use registration to suggest type only with verified mapping; unresolved/mismatch stays reviewable, no silent rewrite of historical record. External lookups and photo/OCR must distinguish evidence from current value; privacy, offline behavior, original image retention, and field-by-field confirmation are separate dependencies.

## 7. Synthetic calculation oracle
Executed 24 locally reasoned synthetic checks via a minimal JS relationship oracle in research chat, 24/24 matched expected labels/values. This is a specification illustration, NOT production Dart tests, UI runtime, independent source implementation or device evidence. Inputs below are integer minutes relative to date; blank = absent. Apply to either relationship.
| ID | Start | End | Duration | Expected |
|---|---:|---:|---:|---|
| C01 | 550 | 645 | | derive duration 95 |
| C02 | 1410 | 1510 | | derive duration 100 |
| C03 | 1410 | | 100 | derive end 1510 |
| C04 | | 70 | 100 | derive start -30 |
| C05 | 550 | 645 | 95 | consistent |
| C06 | 550 | 645 | 97 | mismatch +2 |
| C07 | 550 | 646 | 97 | mismatch +1 |
| C08 | 550 | 645 | 94 | mismatch -1 |
| C09 | 550 | 550 | | derive duration 0 |
| C10 | 550 | 550 | 0 | consistent |
| C11 | 1410 | 70 | | invalid |
| C12 | 0 | 1440 | | invalid |
| C13 | 0 | 1439 | | derive duration 1439 |
| C14 | 0 | | 1440 | invalid |
| C15 | 0 | | -1 | invalid |
| C16 | | | 100 | insufficient |
| C17 | | | | insufficient |
| C18 | 550 | | | insufficient |
| C19 | | 645 | | insufficient |
| C20 | | 0 | 0 | derive start 0 |
| C21 | -30 | 70 | 100 | consistent |
| C22 | 0 | 1441 | 60 | invalid |
| C23 | 550 | 645 | 1440 | invalid |
| C24 | 550 | | 0 | derive end 550 |

Oracle algorithm: validate supplied duration range; if both endpoints present validate span, derive if target absent else compare exact integer minutes; else if duration and one endpoint present derive other; otherwise insufficient. No timezone parsing, field presence codec, persistence or input validation UI tested.

## 8. Proposed workflow acceptance (NOT RUN)
A01 manual mismatch → cancel (no write) → confirm (manual remains) → reopen; dependency edit recomputes preview but retains manual.
A02 invalid negative span or >=24h → no write even on confirm; explicit next day corrects input.
A03 clear manual → distinguish absent versus request calculation; pending decision before implementation.
A04 compact/expanded toggle + field visibility change preserves stored and draft values.
A05 role preference change does not touch prior history; manual SIC/PIC remains intact; review hidden auto-filled proposal.
A06 continuation draft carries only allowed context; no actual events or original ID; cancel no write.
A07 midnight / date change and crew/aircraft change require visible review; no inferred rollover.
A08 Night absent/zero/full/partial, mixed seat durations; no unsupported allocation or event derivation.
A09 720 raw minutes plus relief evidence; raw/credited isolation; unverified credit withheld.
A10 Simulator, positioning and planned events never contribute actual Flight Block.
A11 airport/aircraft suggestion conflict; source retained, no silent remap.
A12 approach absent/count/multiple approaches; no currency or landing claim.
A13 dirty exit, failed save, durable recovery, owner/CAS, same-ID duplicate attempt; current product contract maintained.
A14 Mobile/Tablet Light/Dark, keyboard, AT, large text, UTC offsets, Unicode and actual persistence on exact build.

## 9. RELATED DOMAIN CHECK and handoffs
Reuse studio AGENTS, status summaries and 2026-11-07 application map as checked in preceding synthesis; no independent full specialist study reread this cycle. Type T090: stable mono operational data / fallback; Color C121: invalid/mismatch/derived/current distinguish without color only; Layout L112 / Interaction I108: preserve action and focus, non-destructive reveal, accessible alternate inputs; Content CD127: actual state/action/consequence, plain English; Web W121: real PWA device and keyboard/reopen proof. Reuse existing scope, no duplicate static candidate research. Send engineering FE04/A01-A03 for interaction gate review; Layout/Content draft state contract; parser common derivation and planned/actual boundary; Type/Color runtime states; Web exact-build PWA/AT/recovery. No product changes, production tests, CI, Figma edits, regulation approval, or automation changes.

## 10. Next phase
Data model and user configuration: check stable identity, visibility versus data, known/custom catalog, reference entities, profile preferences, previous totals, role transitions and configuration Sync against latest MASTER. Broader public help corpus still requires review; stage 01 is a focused synthesis rather than exhaustive coverage of every Logging Entries article.