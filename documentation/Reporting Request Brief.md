# Group Reporting | Reporting Request Brief

Use one brief per request. Record the decisions and link to supporting evidence held in an approved location. Use aggregate counts or synthetic cases in the brief. Mark unresolved details as open and record who will confirm them.

## Request and required output

| Field | Record |
| --- | --- |
| Request reference, title and date received | |
| Requester and business owner | |
| Business question and decision or action supported | |
| Intended audience, access and delivery date | |
| One-off or recurring need, including cadence if applicable | |
| Required measures or columns, detail level, breakdowns and filters | |
| Candidate output, selected format and rationale | |

## Eligible population

| Field | Record |
| --- | --- |
| Business definition of the group and person who confirms it | |
| As-of date or reporting period, including how historical membership is attributed | |
| Scope of countries, entities, worker types, statuses and assignments | |
| Counting unit and treatment of multiple jobs or group memberships | |
| Workday fields or mapping, including identifiers and effective dates | |
| Inclusion and exclusion rules, rule order and exceptions | |
| Missing or ambiguous values, manual overrides and mapping owner | |

## Data and implementation

| Required data or measure | Source and owner | Grain, dates and coverage | Key, mapping or calculation | Access, gaps and agreed treatment |
| --- | --- | --- | --- | --- |
| | | | | |

## Acceptance and delivery

| Field | Record |
| --- | --- |
| Membership checks for included, excluded and borderline cases | |
| Reconciliation source, expected counts or other checks and results | |
| Applicable handling of sensitive attributes, small groups, exports and access | |
| Checks in the chosen output or delivery environment and evidence links | |
| Reviewer, acceptance date, unresolved issues and agreed limitations | |
| Approved output location, delivery status and delivery date | |
| Ongoing owner and refresh or rerun responsibilities, if applicable | |

## Example discovery questions

These examples illustrate the decisions to capture in the brief. Confirm candidate fields and rules for each actual request.

| Example request | Population and data questions | Candidate output and acceptance check |
| --- | --- | --- |
| Product Development at Product Group level | Which Workday attributes identify Product Development workers? What source maps them to Product Group? How should workers shared across groups, unmapped records and historic group changes be treated? | Power BI for recurring comparisons if the model supports the grain. Reconcile Product Group totals to the agreed Product Development population under the chosen overlap rule. |
| Global HR staff list | Does membership follow functional reporting, the HR organisation, job classifications, or a combination? Which countries, entities and worker types count? How should embedded HR and additional assignments be handled? | Workday for a repeatable operational list if security and coverage support it. Check a sample of included and excluded roles across entities and reconcile unique workers at the agreed snapshot. |
| Global Service Technician list | Which job profiles, families or regional equivalents qualify? How should unsupported local mappings, mixed roles or contingent technicians be handled? | Workday for a repeatable list if the regional mapping is supported. Review mapping coverage by region and test that additional assignments are counted as agreed. |
| Manufacturing staff demographics | Does membership follow sites, functions, jobs or a combination? Do support roles at manufacturing sites qualify? Which demographic fields and denominators are appropriate, and how should missing values or small groups be treated? | Start with an ad-hoc investigation for a one-off question. Consider FP Visualiser HTML for an approved aggregate summary. Reconcile group totals to the agreed eligible population and test the applicable disclosure treatment. |
