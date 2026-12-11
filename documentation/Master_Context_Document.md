# Group Reporting | Master Context Document

## Purpose and scope

Develop a repeatable process for People & Capability to handle new and ad-hoc reporting requests about groups of workers in Workday. The process covers the business question, audience, eligibility, data requirements, output selection, build or investigation, validation and delivery. A request can involve a one-off list or analysis, an existing report that can be adapted, or a new report with ongoing ownership.

Potential requests include Product Development reporting at Product Group level, a global HR staff list, a global Service Technician list, and demographic analysis of manufacturing staff. Each requires its own membership rule and coverage checks. Treat these as examples during setup.

## Source ownership

| Source | How to use it |
| --- | --- |
| Workday | Candidate source for worker, assignment, organisation, location, job and effective-dated attributes. Verify the fields, report data source, security, coverage and history for each request. |
| [HR Data and Metrics Dictionary](<../../HR_Data_Dictionary/documentation/HR Data and Metrics Dictionary.md>) | Use the owning project's confirmed shared definitions within their stated scope. Review confirmation status and raise unresolved definitions with the relevant owner. |
| [HR Metrics Measure Library](<../../SM_HR_Metrics_Model/documentation/Measure Library.md>) | Check existing Power BI measure definitions and implementation evidence. Verify that the available data grain and dimensions support the requested cohort and periods before considering reuse. |
| [FP Visualisations project](../../FP_Visualisations/README.md) | Consult for examples of local HTML viewers and snapshots intended for personal use. For a request intended for other recipients, confirm the approved delivery method and the data that would be embedded or exposed. |
| Local reference copies in `external_documentation/` | Use the dictionary and measure library copies and `dax_flat.csv` as reference snapshots. Verify freshness and scope against the owning source when a request depends on them. |

The business owner confirms the intended membership. The analyst records how the verified fields and mappings implement that intent, identifies exceptions and tests the result. Where evidence leaves some workers unclassified, document the gap and resolve the material cases with the relevant owner.

## Project records

- [Reporting Request Process](<Reporting Request Process.md>) owns the reusable workflow and output selection criteria.
- [Reporting Request Brief](<Reporting Request Brief.md>) captures decisions and evidence for an individual request. Retain completed briefs and supporting evidence in an agreed location with appropriate access.
- The existing Group Reporting Tracker workbook is the proposed register for request status and links to briefs or outputs, subject to the pilot confirming its use and fields.
- [Backlog](Backlog.md) owns work to develop and pilot the process.
- [Decision Log](<Decision Log.md>) records project-wide decisions and open items.

Start with BL-001 in the [Backlog](Backlog.md) to trial intake and select a pilot request. Use that pilot to verify eligibility and data coverage, then test the chosen delivery path before refining the workflow.
