# Mad City pilot: LeadPerfection and ORBT, tested with kane-cli

This repository holds everything from the pilot: the requirements written from the live sites, the test cases kane-cli generated from them, and the values those tests use. You can run two things from it:

- **Flow A: site-wide checks.** 33 read-only tests across LeadPerfection. They change nothing.
- **Flow B: booking to availability.** One test books an appointment in LeadPerfection and confirms the slot in ORBT. It creates a real lead.

A picture walkthrough of the pilot is in `docs/walkthrough/index.html`.

## Before you start

You need:

- macOS with Google Chrome
- kane-cli, and a TestMu AI account to sign in to it
- A Microsoft login for the LeadPerfection and ORBT test sites that has no second sign-in step (no code or approval prompt)

Install kane-cli (macOS, Homebrew) and sign in:

```bash
brew install lambdatest/kane/kane-cli
kane-cli login --oauth
```

Clone the repository and run every command below from its top folder:

```bash
git clone https://github.com/RishabhLambdaTest/renuity-lp-orbt-kane.git
cd renuity-lp-orbt-kane
```

Then open `.testmuai/variables/assurance.json` and fill in the two login values, which are blank in the repository:

```json
"login_user":     { "value": "your-test-login@example.com", ... },
"login_password": { "value": "your-password", "secret": true, ... }
```

Do not commit this file after filling it in.

## Flow A: site-wide read-only checks

**What it does.** Signs in and checks pages across LeadPerfection: the Start dashboard, navigation, prospect search and detail, cold-call search, call-center pages, reports, calendars and maps. Nothing is created, edited or sent.

**Try three tests first** (sign-in, sign-out and the Start dashboard; about 10 minutes):

```bash
kane-cli testrun run .testmuai/tests/microsoft-sign-in-opens-start-with-the-user-s-name_test.md .testmuai/tests/log-out-returns-to-login_test.md .testmuai/tests/start-dashboard-exposes-named-metrics-and-overview-panels_test.md --parallel 1 --name lp-smoke
```

**Run all 33** (four browsers at a time; about 45 minutes):

```bash
kane-cli testrun run --from-context t-1,t-2,t-3,t-4,t-5,t-6,t-7,t-8,t-9,t-10,t-11,t-12,t-13,t-14,t-15,t-16,t-17,t-18,t-19,t-20,t-21,t-22,t-23,t-24,t-25,t-26,t-27,t-28,t-29,t-30,t-31,t-32,t-33 --parallel 4 --name lp-site-wide
```

**What to expect.** In the pilot, 28 of the 33 passed. The 5 that failed:

| Test | Note |
|---|---|
| Job search returns matching last-name jobs | Likely test data: uses the last name in `matching_last_name` |
| Job search excludes a known non-matching job | Likely test data |
| Milestone grid shows progress columns | Not reviewed yet |
| Side-menu Home returns to Start | Not reviewed yet |
| Training shows Watch Now buttons | Not reviewed yet |

**Values this flow uses.** `matching_last_name` and `nonmatching_last_name` (for the search tests), and `map_from_date` and `map_to_date` (for the CanvassMaster map). Change them in `assurance.json` if your data differs.

Do not run every file in `.testmuai/tests/` at once. The folder also holds tests that save changes, which are meant to be run one at a time and on purpose.

## Flow B: a booking in LeadPerfection shows in ORBT

**What it does.** In one test: signs in to LeadPerfection, creates a lead with an appointment on a prospect, transfers it to a market, saves, waits for the sync, then signs in to ORBT and checks that market's slot.

**This flow creates a real lead and appointment every time it runs.** Use a test prospect.

**1. Set the values** in `.testmuai/variables/assurance.json`. The pilot used:

| Value | Meaning | Pilot value |
|---|---|---|
| `e2e_prospect_id` | Prospect to book on | 1554185 |
| `e2e_product` | Product | Bath |
| `e2e_sales_rep` | Sales rep, as shown in the dropdown | Stephens, Luke |
| `e2e_appt_date`, `e2e_appt_time` | Appointment date and time | 12/12/2026, 12:00pm |
| `e2e_lead_market` | Market code to transfer the lead to | DL |
| `e2e_orbt_market` | The same market, as ORBT names it | Duluth (DL) |
| `e2e_orbt_day`, `e2e_orbt_slot` | Day and slot to read in ORBT | Sat Dec 12, 12pm |
| `e2e_orbt_expected_state` | What the slot should show afterwards | Full |

The ORBT slot follows from the appointment time: before 12:00 is 7am, 12:00 to before 15:00 is 12pm, 15:00 to before 18:00 is 3pm, 18:00 onwards is 6pm.

Pick a slot that shows "1 opening" in ORBT before the run, so the change to "Full" is visible. Each run uses up that opening, so choose a new date or time for the next run.

**2. Run the booking test** (about 12 minutes):

```bash
kane-cli testrun run .testmuai/tests/first-transferred-appointment-appears-in-its-time-mapped-3_test.md --parallel 1 --name lp-orbt-first-booking
```

**3. Check the same booking on Sales Assignment** (read-only; about 9 minutes):

```bash
kane-cli testrun run .testmuai/tests/saved-set-appointment-appears-under-its-assigned-sales-rep_test.md .testmuai/tests/saved-assigned-appointment-is-excluded-from-unassigned_test.md --parallel 1 --name lp-assignment-readonly
```

**What to expect.** In the pilot the booking test passed all 15 steps: Duluth (DL), Sat Dec 12, 12pm went from "1 opening" to "Full". Both Sales Assignment tests passed.

When the booking test passes, confirm that the last step's summary names your market and day. `PILOT-FLOW-GUIDE.md` has the full detail: every value, how to pick them, and the plan for other markets.

## Seeing the evidence

Every run saves one evidence pack in `.testmuai/evidence/`, with a screenshot, logs and a pass or fail for each step. The run prints the pack's name when it ends. Open it in the viewer:

```bash
kane-cli evidence serve .testmuai/evidence/NAME-OF-THE-PACK.evidence
```

The command prints a viewer link; open it in your browser. The pilot's own recordings are linked in `evidence/README.md`.

## What is in this repository

| Path | What it is |
|---|---|
| `leadperfection-requirements.md` | Requirements for the whole LeadPerfection site, written from the live site |
| `e2e-lead-to-orbt-requirements.md` | Requirements for the booking-to-ORBT flow and the Sales Assignment check |
| `.testmuai/tests/` | Every test kane-cli generated. Files ending `-2` or `-3` are newer versions of the same test; use the highest number |
| `.testmuai/variables/assurance.json` | The values the tests use, with the login left blank |
| `.context/` | kane-cli's record of the use-cases, acceptance criteria and tests. Do not edit by hand |
| `PILOT-FLOW-GUIDE.md` | The detailed guide to Flow B |
| `docs/walkthrough/` | The picture walkthrough of the pilot |
| `evidence/` | Links to the pilot's recorded runs |

## Limits to know

- **One division, one market.** Everything here was proven on Mad City, and Flow B on the Duluth (DL) market only.
- **The site address is written into the tests.** They open the Mad City address, so another division needs the tests regenerated from the requirements or a first run with `--override-start-url`. Neither has been tried yet.
- **A second booking on the same slot** left ORBT at "Full" in the pilot and did not show "Over capacity". That test is in the folder but is not a proven pass.
- **Tests that edit prospect and job details** are in the folder but have not been run. They need records you are happy to have changed.
- **Changing a test.** Do not edit test files by hand. Edit the requirements document and let kane-cli regenerate: `kane-cli maintain reconcile --from ./e2e-lead-to-orbt-requirements.md --source-id e2e-lead-to-orbt-requirements --mode agent`.
