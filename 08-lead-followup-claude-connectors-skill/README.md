# Automate Lead Follow-Up with Claude Connectors + a Custom Skill

Claude reads a real-estate lead workbook through the Google Drive connector, and a custom skill called `lead-triage` ranks each new lead and drafts follow-ups for the High-priority ones. The skill does not send anything and does not change the sheet.

## What was built

- **Google Drive connector in Claude**, which reads the Leads and Inventory tabs of the workbook.
- **Custom skill `lead-triage`**, created manually in Claude's plugin editor. It runs when the user says "triage today's leads".

## How it works

1. The skill reads Status = New rows from the Leads tab, so older unprocessed rows are included. Contacted rows are skipped.
2. A lead is **complete** when it has a name, contact, source, budget, area, and property type. An invalid budget counts as incomplete.
3. A **match** needs an available listing in the same area and property type with an asking price at or below the lead's budget.
4. Each lead gets a priority:

| Priority | Rule | Suggested action |
|---|---|---|
| High | Complete lead, budget match, referral or hot listing inquiry | Offer a call or viewing |
| Medium | Complete lead, budget match, cold lead or advertisement | Confirm purchase timing or preferences |
| Low | Incomplete, no budget match, or unrecognized source | Request missing details, clarify budget, or verify the source |

5. Results are sorted High, then Medium, then Low. Each High lead gets a draft SMS. The drafts are not sent.

## Test results (26 November 2026, fictional data)

The test workbook had seven leads and five listings. The connector check returned six leads created that day and all five listings. The triage run processed six New leads and skipped L07, which was Contacted.

| Lead | Result | Reason |
|---|---|---|
| L01 | High | Referral; P01 available at exactly the budget |
| L02 | High | Hot listing inquiry; P02 within budget |
| L03 | Medium | Advertisement; P03 within budget |
| L04 | Medium | Cold lead; P03 matches budget exactly, with no headroom |
| L05 | Low | P04 sold; the only available Mirpur listing (P05) is over budget |
| L06 | Low | Budget matches, but the contact field is missing |

## Limitations (from the report's reflection)

- The same High priority is given to a lead who can pay the exact asking price and to one with room in their budget. Showing the budget difference beside each match would separate these cases without changing the tiers.
- The fallback for unrecognized sources (route to Low for verification) was not exercised in the test.

## Evidence

Screenshots (redacted: sidebars with other projects, contact columns, and URL bars removed):

- `screenshots/01-lead-triage-skill-created.png`: the lead-triage skill in Claude's plugin page.
- `screenshots/02-claude-reads-google-sheet.png`: Claude reading the Leads and Inventory tabs.
- `screenshots/03-connect-google-drive.png`: the Google Drive connector.
- `screenshots/04-inventory-tab.png`: the Inventory tab of the workbook.
- `screenshots/05-leads-tab.png`: the Leads tab of the workbook.
- `screenshots/06-end-to-end-test-skill.png`: the end-to-end triage run.
- `screenshots/07-lead-triage-skill-enabled.png`: the skill enabled in the project.

On Google Drive, not in the repo: the end-to-end test recording (`Module_8_Real_Estate_Lead_Triage_End_to_End_Test.mov`) and the assignment report (`Module_8_Report_Real_Estate_Lead_Triage.pdf`).

## Files

- The `lead-triage` skill file (`SKILL.md`): not yet in this repo. Add it after checking it for personal data.
