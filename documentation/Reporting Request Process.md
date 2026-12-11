# Group Reporting | Reporting Request Process

Use the [Reporting Request Brief](<Reporting Request Brief.md>) for each request. For a straightforward request, keep the brief short and record enough evidence to reproduce the result. Revisit the scope with the requester when eligibility, data coverage or delivery constraints materially change what can be provided.

## 1. Intake and requirements

Capture the question or decision the output will support, the requester and business owner, the intended audience, the due date and whether the need is one-off or recurring. Agree the required level of detail, dates or periods, geographies, measures, filters and any need for a worker-level list. Determine whether an existing report already meets the need or can be adapted. Use the tracker and brief location agreed for the pilot.

**Ready for discovery when** the requester and analyst agree on the question, audience and minimum useful output, and can identify the person who will confirm eligibility.

## 2. Define who is eligible

Write the business definition in plain language and confirm it with the relevant owner. Set the effective date or period and clarify which entities, countries, worker types, statuses and assignments count. Decide how to treat multiple jobs, transfers or reorganisations, contingent workers, leave and other edge cases when they can affect membership. Specify whether the output counts workers, positions, assignments or events and how overlaps will be handled.

Translate the business definition into rules using verified Workday fields, identifiers, organisational hierarchies or owner-approved mappings. Document rule order, exception handling, mapping ownership and treatment of unmapped or ambiguous workers. Specify whether group attribution for historical reporting uses membership at the report date or membership at the relevant historical date. Record any manual review required to resolve cases.

**Ready for the data check when** the analyst can explain why a representative eligible, excluded, and borderline case would be treated as specified.

## 3. Determine what data is available

Inspect available Workday reports and approved data sources. For each required field or measure, record the source, record grain, time coverage, access, and required joins or mappings. Confirm that reporting security, missing values and regional differences allow the intended coverage. Assess whether an existing Power BI model supports the requested group and time period at its stored grain. Use definitions and model evidence from the owners listed in the [Master Context Document](Master_Context_Document.md).

Review safe samples covering included and excluded cases, ambiguous assignments, exceptions and material regional variants. Check duplicate keys, join cardinality, unmapped records and effective-date boundaries where applicable. Reconcile comparable counts to an independent source or approved baseline where available, using the same date, scope and counting unit. Record the gap and its effect where coverage or reconciliation is incomplete.

**Ready for design when** the analyst can state which requirements the available data supports and the requester has agreed any limitation that changes the deliverable.

## 4. Select the output

| Output | Choose it when | Check before committing |
| --- | --- | --- |
| Workday report | Authorised users need an operational list or repeatable view that Workday can produce directly. | Report data source, prompts, effective-date behaviour, worker versus assignment grain, security and report ownership. |
| Power BI report | Users need recurring metrics, comparison, trends or interactive breakdowns. | Model grain, population mapping, historical coverage, measure definitions, access, refresh and ongoing ownership. |
| FP Visualiser HTML report | The audience needs a point-in-time visual summary or an interactive explanation that can be shared as approved HTML. | Data embedded in the file, audience and distribution method, allowed interactions and whether the output must be rebuilt for later periods. |
| Ad-hoc data analysis investigation | A one-off question or exploratory request needs findings, a method and limitations, with a repeatable report to be considered if a recurring need emerges. | Appropriate data access, reproducibility, review of the analysis and an agreed way to share the findings. |

Agree the output, required content, layout or level of detail, acceptance checks and ownership with the requester. Choose the simplest option that supports the agreed use.

## 5. Build, validate and deliver

1. Build the agreed report or perform the analysis against the confirmed rule. Record the source version or extraction date, rule or mapping version, assumptions, evidence and material limitations in the brief or a restricted evidence location.
2. Validate membership and reconcile counts, matching the period, geography and counting unit. Check relevant blanks, duplicates, exceptions, denominator rules and edge cases. For sensitive breakdowns, establish and apply the applicable aggregation, disclosure and access requirements before sharing.
3. Check the intended output in its delivery environment. For Workday, test prompts, as-of behaviour and intended user access. For Power BI, test the affected measures, filters and interactions in Desktop and verify service access or refresh separately when in scope. For HTML, check the rendered file, interactions and data exposed to recipients. For an investigation, check that the results can be reproduced and that the conclusions reflect the evidence and limitations.
4. Record requester acceptance, any limitations, access, output location and ongoing ownership where relevant. Obtain the applicable authorization before publishing, modifying a remote resource, triggering a refresh or sending communications. Record the delivery and close the request in the agreed register once the acceptance criteria and delivery are evidenced.
