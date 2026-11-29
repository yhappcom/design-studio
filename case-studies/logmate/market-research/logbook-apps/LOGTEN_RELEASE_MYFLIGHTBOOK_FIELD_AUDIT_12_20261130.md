# Release history and public field registry audit 12
2026-11-30 | MARKET SOURCE RECORD, NOT PRODUCT SPECIFICATION

## Sources and scope
- LogTen release history: https://apps.apple.com/kr/app/logten-pilot-logbook/id837274884?platform=ipad
- LogTen analysis: https://logten.com/blog/update-logten-pilot-logbook-2024-3-streamline-your-workflow-with-advanced-analyze-features/
- LogTen career reports: https://logten.com/blog/get-your-pilot-logbook-interview-ready/
- LogTen guide index: https://support.logten.com/en/collections/13713784-user-guides (217 displayed articles, 41 previously reviewed; no new remaining guide bodies established by this pass).
- MyFlightbook: https://myflightbook.com/logbook/mvc/pub/PropertyTable ; https://myflightbook.com/logbook/mvc/pub/ImportTable
- Historical document ledger 399 not deduplicated. No addition of overlapping windows or field rows to document count. No runtime, parser execution, regulation validation, or new screenshots. Existing ForeFlight attachment and derivative sheets only; APDL/CrewLounge original acquisition gap unchanged.

## Release correction
2026.3.0 Sep 28: iPhone/iPad import; 2026.3.3 Oct 15: expanded airline/logbook import; 2026.4.0 Oct 21: groups and UI changes; 2026.5.0 Nov 6: audit and live ACARS scanning/photo; 2026.5.1 latest visible: import autofill settings and audit improvements. March beta evidence is historical. Current release claims do not establish actual file coverage, local processing, offline recognition, no retention, or write semantics. No absolute date inferred for latest visible relative label. 2024.3 article describes adaptable groups and hierarchical analysis. Career article describes prepared reports, audit-to-correction and shared PDF/CSV intake; not independent completeness evidence.

## PropertyTable
954 exposed lines, property definition rows 42–932 = 891 displayed rows, all definition lines retrieved via overlapping windows and screened. Airline-oriented meanings examined closely; peripheral aviation scope-screened. Count is displayed rows, not deduplicated IDs or unique meanings. Seven storage types: integer, decimal, Boolean, date, UTC date/time, text, currency. Flags influence aggregation, recent suggestions and case. Numeric storage type is not semantic eligibility.
| Family | Representative exposed lines | Distinction |
|---|---|---|
| Role and credit | 43,194–195,236,297,614,656,784,798,805,807,828–829 | Acting, assigned, supervised, credited, solo, sole manipulator differ |
| Clocks | 102,187–188,262,298–299,335–336,547–548,758–759,770–771 | movement-based block, crew, duty, FDP, reservation, lesson, schedule differ |
| Crew and task | 543–545,641,715–721,751,761–763,774 | names, task time, whole-flight monitoring, seat and relief time differ |
| Conditions | 444,626,640 | IFR vs IMC; recorded intersection vs marginal times |
| Counts | 109–162,511–512,518,852–853 | overlapping subsets, unspecified night, monitored vs flown |
| Training | 549–553,655,886–887 | check flag, training role and time differ |
| Other | 706,756,910 | pay and replicated-record flag are not identity/credit proof |
| Header/flags | legend and examples | numeric rate, maximum, meter, money not necessarily summable; suggestion exclusion not deletion |

Property rows 179 (arrival battery label vs departure description) and 838 (takeoff label vs landing description) conflict internally; import guide repeats at lines 181 and 171. Some landing flags differ across subtypes. Hold mappings; no guessed correction or untested runtime defect claim. Line locators refer to extracted public text, may shift.

## ImportTable
288 exposed lines. Core 5–33, recognition rules 34–37, optional definitions 38–266 reviewed over overlapping windows; full relevant span 5–266 covered. Wrapped rows and four-column layout prevent treating line count as unique fields. Date, registration, generic duration required by source; anonymous internal reference is not observed registration. Model used for unresolved registration. Full-stop subsets and night relation are source rules, not verified universal law. UTC endpoint timestamps expressed using local calendar format; no equivalence to company OOOI established. Exact optional header recognition and English yes/no; locale-sensitive dates and numbers. Numeric column type merges amounts, rates, counts and durations; date includes date/time. Source-issued ID permits update in source product, not write authority in target. No original sample import.

## Open
LogTen remaining body links not resolved in this pass, index accessible. Linked MyFlightbook resources and actual sample import not complete. Safelog denominator unconfirmed. Prior APDL and CrewLounge binary blockers unchanged; no new attachment. No overall completion claim.
