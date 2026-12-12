# Evaluation and handoff

## What the product does

Petition Review helps a person filing without a lawyer check the incident section of an Indiana PO-0100 petition before signing. The flagger uses fixed rules and does not use AI. Optional reminders identify missing incident details, one described incident on a stalking petition, and common patterns that might be confidential. A reviewer can jump to the relevant answer and return to see the check update. The final step produces a practice PDF in the browser. The demo uses fictional inputs and sends nothing to a court.

## What we tested

| Synthetic case | Observed behavior |
|---|---|
| Missing date or place | A reminder names the missing fields and the review button focuses the first missing field. |
| One described stalking incident and one blank row | The blank row does not satisfy the check. |
| Two described incidents with complete fields | The single-incident reminder clears. |
| Phone-shaped text in a sample narrative | The privacy reminder points to that narrative. A ten-digit reference can trigger the same reminder. An email address is missed. |
| A missing field remains | The petitioner can continue to the practice PDF screen. |

These are functional checks, and the class reviewed the earlier prototype. We have no verified baseline or measured effect on denials. Text patterns can miss confidential details or flag harmless text. The tool never invents missing facts or decides whether a person qualifies.

## Evaluation and decision

Give first-time filers matched fictional cases in the ordinary filing flow and in a version with the optional check. State the goal without pointing to the feature, observe without coaching, and record the share of known omissions corrected before export. Also record completion time, abandonment, privacy false alarms and misses, and whether anyone interpreted a reminder as required. Report denominators and distinguish this usability result from any court outcome.

Ask Bob Rath to authorize a small usability comparison using fictional cases and designate an Office of Judicial Administration (OJA) reviewer. The reviewer would check wording, the PO-0100 / PO-0104 separation, and the proposed placement inside the existing protection-order e-filing provider. Keep normal filing available if the check fails or is skipped. Move to a court-outcomes study only with approval, reliable case labels, and an appropriate baseline.

## Handoff

- Keep the review inside the petitioner workflow. Direct each actionable reminder to the field it describes, and keep the path to the practice PDF available.
- Have the OJA reviewer and an advocate review wording and document visibility. Confirm the current form revision and retest PDF alignment when it changes.
- Keep rules and any sample data synthetic in the demo. A pilot owner should track rule changes, accessibility findings, and how omissions are labeled.

[Indiana protection-order forms](https://www.in.gov/courts/iocs/publications/po-forms/) · [Indiana Trial Rule 86(E)](https://rules.incourts.gov/Content/trial/rule86/current.htm)
