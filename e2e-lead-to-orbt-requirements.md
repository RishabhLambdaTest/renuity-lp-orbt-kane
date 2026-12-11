# End-to-end: LeadPerfection appointment to ORBT availability (Mad City)

Source: a manual walk of both sites on 10 December 2026. All changing values are test variables.

Sign-in for both sites: click "Continue with Microsoft" (LeadPerfection only), then sign in with {{login_user}} and {{login_password}}, and answer "No" to "Stay signed in?".

## Feature 1: Create a lead with a set appointment for an existing prospect (LeadPerfection)

Site: {{e2e_lp_url}} (the LeadPerfection address of the division under test; each division has its own address, for example Mad City). Every LeadPerfection page in this document is opened under this address.

- [CHANGES DATA] The Contact Detail page for a prospect opens at /LeadDetail.html?CustID={{e2e_prospect_id}} and shows "Prospect ID: {{e2e_prospect_id}}" and a "LEAD / APPOINTMENT INFO" table.
- [CHANGES DATA] Clicking the plus icon titled "Create New Lead" on a prospect that already has a lead within 90 days shows the prompt "A lead already exists within the past 90 days. Are you sure you want to create another new lead?" with Yes and No.
- [CHANGES DATA] The duplicate-lead prompt appears immediately after the plus icon is clicked, before the "LEAD / APPOINTMENT" window opens. It is the only confirmation in this flow: no confirmation or Yes button appears after the appointment is saved.
- [CHANGES DATA] Choosing Yes adds one new row to the LEAD / APPOINTMENT INFO table and opens the "LEAD / APPOINTMENT" window for that prospect.
- [CHANGES DATA] The window has Product, Qty, Sales Rep, Source, Sub-Source, Appointment Dt (a date box and a time list), quick time links 10:00am, 2:00pm, 6:00pm and 7:00pm, and status options Data, Set, Verified, Confirmed and Other. Market is filled in automatically with the prospect's home market (for example MAD-MAD) and its list is locked until Transfer is used.
- [CHANGES DATA] Next to the Market field is a link "Transfer". Clicking Transfer makes the Market list show all markets, and the tester can then pick another market. For this flow the tester clicks Transfer and picks the market whose code is {{e2e_lead_market}} as the last action before saving, after all other fields are filled; a market picked earlier can be reset to the home market by later field changes.
- [CHANGES DATA] Source and Sub-Source are required. Clicking the blue checkmark "Save Info" icon in the LEAD INFO panel header with them empty highlights both fields and does not save the appointment.
- [CHANGES DATA] With Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}}, Sub-Source {{e2e_sub_source}}, Appointment date {{e2e_appt_date}}, time {{e2e_appt_time}} and status Set, clicking the save button saves the lead. The save button is the round blue checkmark icon titled "Save Info" in the header of the LEAD INFO panel inside the window; it has no text label, and it is not in the window title bar.
- [CHANGES DATA] After saving, the APPOINTMENT HISTORY table in the window shows a row with the appointment date and time, and the lead row in the LEAD / APPOINTMENT INFO table shows the product, "Set", the appointment date and time and, in the MARKET column, {{e2e_lead_market}}.

## Feature 2: ORBT slot availability display (read-only)

Site: {{e2e_orbt_url}} (the ORBT Availability page). The division button and market to inspect are the ones the lead belongs to: division {{e2e_orbt_division}}, market {{e2e_orbt_market}}.

- [READ] The page is titled "Slot Availability" and shows "Updated <time> · refreshes every 2 min".
- [READ] Division buttons are Mad City, West, East, Northeast, HomeOrg and Statewide. Division {{e2e_orbt_division}} lists its markets, including {{e2e_orbt_market}}.
- [READ] Each market shows days, and each day shows four slots: 7am, 12pm, 3pm and 6pm. Each slot shows one state: a number of openings, "Full", "Over capacity" or "No advisor".
Rule for testers (procedure only, not something to assert): stay on the Availability page; do not open or change the Capacity or Access pages.

## Feature 3: An appointment set in LeadPerfection is reflected in ORBT

Slot mapping given by the customer on 11 December 2026: ORBT slot 7am (Morning) holds appointments from 00:00 to before 12:00; 12pm (Afternoon) holds 12:00 to before 15:00; 3pm (Late Afternoon) holds 15:00 to before 18:00; 6pm (Evening) holds 18:00 to before 00:00. Availability is counted in the lead's market, so the ORBT market to inspect is the one the lead was transferred to.

How to perform the LeadPerfection part (procedure only, not something to assert): open the Contact Detail page for {{e2e_prospect_id}}; click the plus icon "Create New Lead"; choose Yes on the duplicate-lead prompt; wait for the "LEAD / APPOINTMENT" window; fill Product, Qty, Sales Rep, Source, Sub-Source; fill Appointment date and time; choose Set; then, as the last action before saving, click Transfer next to Market and pick the market with code {{e2e_lead_market}} and confirm the Market list shows it selected; click the blue checkmark "Save Info" icon. Each of these is its own action. The only check before moving to ORBT is that the APPOINTMENT HISTORY table in the window shows a row with the appointment date and time (shown in the form 12/14/26 10:00am). Do not assert that the whole sequence happened. A second appointment repeats the same procedure from the plus icon.

- [CHANGES DATA] After an appointment is saved in LeadPerfection (Feature 1) and at least 3 minutes have passed, the ORBT Availability page shows, for market {{e2e_orbt_market}}, day {{e2e_orbt_day}}, slot {{e2e_orbt_slot}}, the state {{e2e_orbt_expected_state}}.
- [CHANGES DATA] After a second appointment is saved for the same sales rep, date and time and at least 3 minutes have passed, the same ORBT slot shows "Over capacity".

## Feature 4: The assigned appointment shows under its sales rep on Sales Assignment (LeadPerfection, read-only)

Page: Sales > Assignment (Assignment.html under {{e2e_lp_url}}). The page has a Market selector, a date box, a Refresh button, an "Unassigned Appointments" section and a "Sales Rep / Assigned Appointments" section, each with the columns Morning, Afternoon, Late Afternoon and Evening.

After an appointment has been saved in Feature 1 with status Set for sales rep {{e2e_sales_rep}}, market {{e2e_lead_market}}, date {{e2e_appt_date}} and time {{e2e_appt_time}}:

- With Market set to {{e2e_lead_market}} and the date box set to {{e2e_appt_date}}, clicking Refresh lists {{e2e_sales_rep}} in the "Sales Rep / Assigned Appointments" section.
- The row for {{e2e_sales_rep}} shows an appointment entry with the time {{e2e_appt_time}} and the status Set.
- That appointment is not listed in the "Unassigned Appointments" section.

Rule for testers (procedure only, not something to assert): only read this page; do not drag, move or reassign any appointment on it.
