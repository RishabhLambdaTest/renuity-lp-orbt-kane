# LeadPerfection to ORBT: automated booking check with kane-cli

Handover guide for running the pilot flow on other markets and divisions.

**Status on 11 December 2026:** the first-booking flow passes end to end in kane-cli on Mad City: a booking made in LeadPerfection and transferred to Duluth (DL) turned the ORBT slot from "1 opening" to "Full". The second-booking test saved both bookings, but the slot stayed "Full" and did not show "Over capacity"; whether it should is an open question. See "Current status" at the end.

## 1. What the flow does

One test, run by kane-cli in a real Chrome browser, with no manual steps:

1. Opens LeadPerfection and signs in through Microsoft.
2. Opens the Contact Detail page of an existing prospect.
3. Clicks the plus icon "Create New Lead" and answers Yes to the duplicate-lead prompt.
4. Fills Product, Qty, Sales Rep, Source and Sub-Source.
5. Fills the appointment date and time and selects status Set.
6. Clicks Transfer next to Market and picks the target market. This is the last change before saving.
7. Clicks the blue checkmark "Save Info" in the LEAD INFO panel.
8. Confirms the appointment appears in APPOINTMENT HISTORY.
9. Opens ORBT, signs in, and stays on the Availability page.
10. Checks the page: heading, update line, divisions, markets, four slots per day.
11. Waits at least 3 minutes for the sync, then reads the slot for the lead's market, day and time and checks it shows the expected state.

A second test repeats steps 3 to 8 for a second booking on the same slot and checks the slot shows "Over capacity".

## 2. What you need

- kane-cli installed and a TestMu AI account.
- Google Chrome on the machine that runs the tests.
- A LeadPerfection and ORBT login that signs in with Microsoft and has no second sign-in step (no Authenticator approval or code).
- This folder, copied as it is. It holds three things kane-cli needs:

| Path | What it is |
|---|---|
| `e2e-lead-to-orbt-requirements.md` | The requirements the tests were generated from |
| `.context/` | kane-cli's record of use-cases, criteria and tests. Do not edit by hand |
| `.testmuai/tests/` | The generated tests |
| `.testmuai/variables/assurance.json` | The values you change per run |
| `handover-variables.template.json` | The same values with the login left blank, as a starting point |

## 3. Values you change

All of these live in `.testmuai/variables/assurance.json`. Change the `value` of each entry; leave the names as they are. The tests need no editing.

The three address and division entries take effect once the tests are regenerated (see "Current status"). Until then the tests open the Mad City address.

| Variable | What it is | Value used in the pilot |
|---|---|---|
| `login_user` | Microsoft login for both sites | the test account |
| `login_password` | Its password | not written here; set it in the file |
| `e2e_lp_url` | LeadPerfection address of the division | https://i417tst11.renuityhome.com/ |
| `e2e_orbt_url` | ORBT Availability page | https://orbt.dev.renuityhome.com/availability |
| `e2e_orbt_division` | ORBT division button the market is under | Mad City |
| `e2e_prospect_id` | Existing prospect to book on | 1554185 |
| `e2e_product` | Product on the lead | Bath |
| `e2e_quantity` | Quantity | 1 |
| `e2e_sales_rep` | Sales rep, as shown in the list (Last, First) | Stephens, Luke |
| `e2e_source` | Lead source (required) | Canvass |
| `e2e_sub_source` | Lead sub-source (required) | Canvass |
| `e2e_lead_market` | Market code to transfer the lead to | DL |
| `e2e_appt_date` | Appointment date, MM/DD/YYYY | 12/12/2026 |
| `e2e_appt_time` | Appointment time, as shown in the time list | 12:00pm |
| `e2e_orbt_market` | The same market as ORBT names it | Duluth (DL) |
| `e2e_orbt_day` | The same day as ORBT writes it | Sat Dec 12 |
| `e2e_orbt_slot` | The ORBT slot the time falls in | 12pm |
| `e2e_orbt_expected_state` | What the slot should show after the booking | Full |

### How to choose the values

- **Slot from time.** 7am holds 00:00 to before 12:00. 12pm holds 12:00 to before 15:00. 3pm holds 15:00 to before 18:00. 6pm holds 18:00 to before 00:00. Use the slot start times (7:00am, 12:00pm, 3:00pm, 6:00pm) as appointment times.
- **Market.** Pick a market that has an advisor in ORBT. A market that shows "No advisor" on every slot will never show a booking. Madison (MAD) is like this today.
- **Expected state.** Look at the slot in ORBT before the run. If it shows "1 opening", expect "Full". If it already shows "Full", expect "Over capacity".
- **Fresh slot each run.** Every run creates a real booking. Use a new date or time for each run, or the slot will already be taken.
- **Day must be on screen.** ORBT shows about six days from today. Pick a date in that range.

## 4. How to run

Sign in to kane-cli once:

```bash
kane-cli login --oauth
```

From this folder, run the first-booking test:

```bash
kane-cli testrun run .testmuai/tests/first-transferred-appointment-appears-in-its-time-mapped-2_test.md --parallel 1 --name lp-orbt-first-booking
```

Then run the second-booking test. It makes a first and a second booking on the same slot and checks for "Over capacity" itself, so `e2e_orbt_expected_state` is not used:

```bash
kane-cli testrun run .testmuai/tests/second-transferred-appointment-displays-over-capacity-in-its-2_test.md --parallel 1 --name lp-orbt-second-booking
```

Each run takes about 8 to 10 minutes and prints where its evidence pack was saved. To open the evidence:

```bash
kane-cli evidence serve <path to the .evidence pack>
```

## 5. How to read the result

- **Passed:** every step passed. Open the last step in the evidence and confirm its summary names your market, day and slot. In one pilot run the last step passed while reading a different market, so this check matters.
- **Failed at a LeadPerfection step:** the booking was not made or not saved. The evidence shows the screen at the failed step.
- **Failed at the last step:** the booking was saved but ORBT did not show the expected state. Check the market has an advisor, the slot mapping, and the state the slot had before the run.

## 6. Plan for other markets and divisions

**Another market in Mad City**

1. In ORBT, find a market with openings and note a slot that shows "1 opening".
2. Set `e2e_lead_market`, `e2e_orbt_market`, `e2e_sales_rep`, date, time, day, slot and expected state.
3. Run the first-booking test, then the second-booking test.

**Another division**

Each division has its own LeadPerfection address, prospects, reps and markets. Per division:

1. Confirm the test login works there and can open Contact Detail and create leads.
2. Pick an existing prospect, a rep and a market with an advisor in ORBT.
3. Set the variables as above.
4. Set `e2e_lp_url` to that division's LeadPerfection address and `e2e_orbt_division` to its ORBT division button.

This has not been run on a second division yet. See "Current status".

**When the application changes**

Do not edit the test files. Edit `e2e-lead-to-orbt-requirements.md` and let kane-cli update the tests:

```bash
kane-cli maintain reconcile --from ./e2e-lead-to-orbt-requirements.md --source-id e2e-lead-to-orbt-requirements --mode agent
```

## 7. Things to know

- **Transfer must be the last change before Save.** When the market was picked earlier in the form, the lead was saved in its home market.
- **Answering Yes creates the lead straight away.** A run that fails after that step leaves an empty lead on the prospect.
- **ORBT is read-only for this flow.** The tests stay on Availability. They never open Capacity or Access.
- **Leads are not cleaned up.** Bookings made by the tests stay on the prospect until someone removes them.
- **One alert seen once.** During a manual transfer, LeadPerfection showed "Error Saving Lead" even though the change was saved. Cause unknown.

## 8. Current status and what is not done yet

| Item | Status |
|---|---|
| LeadPerfection: create lead, set appointment, save, verify history | Passing in kane-cli |
| Required Source and Sub-Source validation | Passing |
| ORBT sign-in and Availability page checks | Passing |
| Transfer to another market inside the automated run | Passing (run 6: lead saved with market DL) |
| ORBT slot shows the booking | Passing (run 6: Duluth, Sat Dec 12, 12pm went from "1 opening" to "Full") |
| Second booking shows "Over capacity" | Not shown (run 7): both bookings saved with market DL, slot went from "1 opening" to "Full" and stayed "Full". Open question for the ORBT team |
| Address and division as variables (`e2e_lp_url`, `e2e_orbt_url`, `e2e_orbt_division`) | Requirements updated; tests not yet regenerated, so today's tests still open the Mad City address |
| Running on another division | Not tried |
| Creating a brand-new prospect | Not covered; the flow starts from an existing prospect |
| Drag-and-drop assignment on the Assignment page | Not covered |

## Sales Assignment checks (read-only)

Two more tests confirm that a saved appointment sits under its sales rep on Sales > Assignment and is not left under Unassigned. They read the booking described by the same values (`e2e_sales_rep`, `e2e_lead_market`, `e2e_appt_date`, `e2e_appt_time`) and create nothing. Both passed on 11 December 2026.

```bash
kane-cli testrun run .testmuai/tests/saved-set-appointment-appears-under-its-assigned-sales-rep_test.md .testmuai/tests/saved-assigned-appointment-is-excluded-from-unassigned_test.md --parallel 1 --name lp-assignment-readonly
```

## What is in this repository

| Path | What it is |
|---|---|
| `leadperfection-requirements.md` | Requirements for the whole LeadPerfection site, written from the live site |
| `e2e-lead-to-orbt-requirements.md` | Requirements for the booking-to-ORBT flow and the Sales Assignment check |
| `.testmuai/tests/` | Every test kane-cli generated. Files ending `-2` or `-3` are newer versions of the same test; use the highest number |
| `.testmuai/variables/assurance.json` | The values the tests use. `login_user` and `login_password` are blank: fill them in locally and do not commit them |
| `.context/` | kane-cli's record of the use-cases, acceptance criteria and tests. Do not edit by hand |
| `docs/walkthrough/` | The picture walkthrough of the pilot (open `index.html`) |
| `evidence/` | Links to the recorded runs and a results summary |
