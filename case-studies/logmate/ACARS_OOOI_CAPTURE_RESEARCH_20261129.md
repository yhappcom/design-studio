# LogMate — ACARS OOOI Image Capture Research
2026-11-29 | Research addendum to [Flight Entry & Calculation](FLIGHT_ENTRY_CALCULATION_RESEARCH_20261129.md) | ADVICE / NOT IMPLEMENTATION APPROVAL

## Objective
Reduce post-flight transcription effort through user-selected images of authorized ACARS AOC OOOI displays or printouts. Market feasibility is documented in the research conversation; no competitor UI, wording or assets are incorporated. No image, OCR accuracy or product runtime has been tested in this study. Product repository remains read-only.

## Platform feasibility
- iOS Native: Apple Vision VNRecognizeTextRequest, on-device processing. https://developer.apple.com/documentation/vision/recognizing-text-in-images
- Android Native: Google ML Kit Text Recognition v2, bundled Latin model candidate for first-use offline availability; do not rely on unbundled download. https://developers.google.com/ml-kit/vision/text-recognition/v2/android
- Flutter: platform-channel adapter or compatible community plugin; assess license, dependency and minimum OS/SDK compatibility, device performance, network behavior before adoption. https://pub.dev/packages/google_mlkit_text_recognition
- Tablet EFB PWA: these native SDKs are not directly available to the web runtime. Separate browser OCR/WASM candidate subject to model cache, offline first-use, storage and MDM tests. Manual entry remains available. No mandatory cloud fallback.

## Proposed pipeline
Authorized camera/gallery input → orientation/crop/contrast preprocessing → on-device OCR (text, positions, confidence when available) → format-specific OOOI parser → typed candidates with source regions → identity/timezone/day-offset review → shared Record Calculation Engine → explicit application to draft → existing canonical Save/receipt. Never transmit to aircraft systems or interact with avionics. Use only in accordance with company photography/device/security policy at a permitted time; no automatic image upload, camera-roll retention or sync. Optional retention policy, privacy, permission and deletion require separate approval; no personal/operational raw examples in shared research repo.

## Field admission
OUT/OFF/ON/IN map respectively to Ramp Out/Takeoff/Landing/Ramp In only if layout/labels and semantics are verified. Optional observed flight number, date, airports, registration and printed Block/Flight duration are candidate evidence, not assumed present. Times may be UTC/local/base or unidentified; never infer zone or dayOffset from photo timestamp or device timezone. Confirm record identity and dayOffsets explicitly. Distinguish actual/scheduled, current/previous sector and multiple messages. A missing field stays missing; ambiguous OCR character or row alignment requires review; no silent correction or fabrication.
Apply candidates to a new or existing draft only after review; existing manual/confirmed data must not be overwritten silently. No auto-save, no duplicate canonical record. Preserve original observations and calculated/current distinctions per existing source-evidence contract.

## Calculation boundary
Reuse MASTER and calculation-engine-spec: integer minutes; two inputs derive third, three compare exactly (zero-minute tolerance); explicit signed dayOffset; negative or >=1440 span/duration hard invalid, zero valid. Block = IN−OUT, Actual = ON−OFF. A printed duration can cross-check but not prove a transcription correct. Never infer Night, Instrument, PIC/SIC, PF/PM or landings from OOOI alone. No new storage or override policy.

## UI proposal
A secondary camera/photo action adjacent to expanded Time fields in Add/Edit Flight, not a new bottom navigation destination. User chooses camera or photo, reviews detected fields and cropped source region, resolves conflict and time meaning, applies to draft, then saves normally. Show unidentified fields as blank/unresolved; recapture or manual correction available. Accessible status and text, not color alone. Existing compact manual path unchanged; exact label/layout deferred to Figma and owner decision.

## POC validation plan (NOT RUN)
1. Obtain company-permitted sanitized/synthetic samples, initially one B737 AOC OOOI layout, then independent aircraft/display/printout layouts. Record truth labels and format/time semantics.
2. Test clean, glare, reflection, skew, blur, clipped, low contrast, orientation, HEIC/JPEG, missing/duplicate rows, 0/O 1/I 5/S 8/B ambiguity, prior sector, scheduled vs actual, UTC/local unknown, midnight/date boundary, inconsistent printed durations.
3. Evaluate exact four-field match rate, per-field precision/recall, false acceptance and abstention, correction count, end-to-end task time versus manual, device latency and first-use offline behavior. Report denominators and per-layout results; no arbitrary accuracy PASS threshold without owner review. Hard gate: zero unreviewed canonical mutations and zero silently accepted ambiguous/unsupported fields in test corpus; any invalid span blocks save.
4. Verify airplane-mode cold start with bundled model, permission denied, corrupt image, cancellation, repeated application, existing record conflict, no network/telemetry leakage and temporary-file cleanup on real iOS/Android. PWA separate; no extrapolation from native.
5. Require actual user-confirmed review, reproducible evidence and owner approval before production or public help claims.

## Handoff
Engineering: isolated native OCR feasibility probe only after approval, parser as separate adapter reusing shared calculation and import review. Design: reserve secondary Time action, review and manual fallback; no final Figma edits. Roster parser track: reuse evidence/candidate gates, no new automation or change of current roster readiness. This addendum is a research candidate, not an approved V1 feature or Work ID.
