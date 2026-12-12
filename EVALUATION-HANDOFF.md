# Evaluation and handoff

## What the product does

Petition Review helps a person filing without a lawyer check the incident section of an Indiana PO-0100 petition before signing. The flagger uses fixed rules and does not use AI. Optional reminders identify missing incident details, one described incident on a stalking petition, and common patterns that might be confidential. A reviewer can jump to the relevant answer and return to see the check update. The final step produces a practice PDF in the browser. The demo uses fictional inputs and sends nothing to a court.

## What we tested

| Synthetic case | Observed behavior |
|---|---|
| Missing date or place | A reminder names the missing fields and the review button focuses the first missing field. |
| One described stalking incident and one blank row | The blank row does not satisfy the check. |
| Two described incidents with complete fields | The single-incident reminder clears. |
| A broad label or an exact duplicate incident | A general label such as "they threatened me" prompts the filer to review the description. Matching date, place, and description prompt a review of the later row. Distinct dates are allowed. |
| Missing grounds, relationship, or county basis | Each reminder opens the corresponding question. The check does not assess venue or eligibility. |
| Phone- or email-shaped text in a public field | The privacy reminder opens the relevant field. A ten-digit reference can trigger a false alarm. A spelled-out phone number can be missed. |
| 1,500 versus 1,501 words across incident descriptions | The length reminder appears above the demonstration threshold and opens the longest description. The ordinary flow stays available. |
| A missing field remains | The petitioner can continue to the practice PDF screen. |

These are functional checks, and the class reviewed the earlier prototype. We have no verified baseline or measured effect on denials. Text patterns can miss confidential details or flag harmless text. The tool never invents missing facts or decides whether a person qualifies.

The October 9 class interview informed the checks. Bob Rath raised brevity and clarity as review goals and gave an example of excessively long filings. Allen County Magistrates Brian Cook and Taylor Beaty described missing petition facts and the value of prompting for detail. Indiana's PO-0102 instructions also call out vague descriptions and identify the county and relationship questions. The 1,500-word review point is a prototype setting to test with staff, and long, relevant accounts should be kept intact.

## Evaluation and decision

Give first-time filers matched fictional cases in the ordinary filing flow and in a version with the optional check. State the goal without pointing to the feature, observe without coaching, and record the share of known omissions corrected before export. Also record completion time, abandonment, privacy false alarms and misses, and whether anyone interpreted a reminder as required. Report denominators and distinguish this usability result from any court outcome.

Ask Bob Rath to authorize a small usability comparison using fictional cases and designate an Office of Judicial Administration (OJA) reviewer. The reviewer would check wording, the PO-0100 / PO-0104 separation, and the proposed placement inside the existing protection-order e-filing provider. Keep normal filing available if the check fails or is skipped. Move to a court-outcomes study only with approval, reliable case labels, and an appropriate baseline.

## Handoff

- Keep the review inside the petitioner workflow. Direct each actionable reminder to the field it describes, and keep the path to the practice PDF available.
- Have the OJA reviewer and an advocate review wording and document visibility. Confirm the current form revision and retest PDF alignment when it changes.
- Keep rules and any sample data synthetic in the demo. A pilot owner should track rule changes, accessibility findings, and how omissions are labeled.

[October 9 class interview notes](https://docs.google.com/document/d/1noKV0dPD4Z36fNEbAecKehBFgdTal9LV-enqqprIPGY/edit?tab=t.4yybgu6m63t3) · [PO-0102 instructions](https://www.in.gov/courts/iocs/files/center-bb-po-form-po-0102.pdf#page=7) · [Indiana Trial Rule 86(E)](https://rules.incourts.gov/Content/trial/rule86/current.htm)
