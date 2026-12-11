---
assurance:
  id: t-61
  base: sha256:d00a73d6dfd4d24a5de0e202ba847d07355798a5aef8967c59821765094595ca
---
# Duplicate-confirmed transferred-market Set appointment appears in lead and history

> On an existing prospect with a lead within 90 days, observe the immediate duplicate prompt before the appointment window, choose Yes, enter the specified appointment data, use Transfer to unlock Market and choose {{e2e_lead_market}} as the last action after all other appointment fields are filled, save using the round blue Save Info checkmark in the LEAD INFO panel header without another confirmation, and observe the new lead and appointment history.

## Step 1

Open https://i417tst11.renuityhome.com/ and, if sign-in is required, continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in?; reach the signed-in LeadPerfection site.

## Step 2 @verifies ac-140, ac-141

Open the existing prospect's Contact Detail at https://i417tst11.renuityhome.com/LeadDetail.html?CustID={{e2e_prospect_id}}, then assert the page shows Prospect ID: {{e2e_prospect_id}} and the LEAD / APPOINTMENT INFO table.

## Step 3

capture baseline: lead row count in LEAD / APPOINTMENT INFO before choosing Yes

## Step 4 @verifies ac-142, ac-143, ac-170

On that prospect's LEAD / APPOINTMENT INFO table, request Create New Lead using its plus icon on a prospect with a lead within 90 days, then assert the prompt reads 'A lead already exists within the past 90 days. Are you sure you want to create another new lead?', offers Yes and No, and appears while the LEAD / APPOINTMENT window is still absent.

## Step 5 @verifies ac-144, ac-145

Choose Yes on the duplicate-lead prompt, then assert LEAD / APPOINTMENT INFO has exactly one more lead row than the captured baseline and the LEAD / APPOINTMENT window opens.

## Step 6 @verifies ac-146, ac-147, ac-148

In the opened LEAD / APPOINTMENT window, inspect the appointment controls, then assert Product, Qty, Sales Rep, Source, Sub-Source, Appointment Dt date box and time list, quick links 10:00am, 2:00pm, 6:00pm and 7:00pm, and status choices Data, Set, Verified, Confirmed and Other are offered.

## Step 7 @verifies ac-177, ac-178

In that LEAD / APPOINTMENT window, inspect Market before using Transfer, then assert it displays the prospect's home market and its list is locked.

## Step 8 @verifies ac-171

In the opened LEAD / APPOINTMENT window, locate the appointment saving control, then assert the round blue checkmark titled Save Info is in the LEAD INFO panel header inside the window, has no text label and is not in the window title bar.

## Step 9

In the LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}}, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}}, Sub-Source {{e2e_sub_source}}, Appointment Dt {{e2e_appt_date}} and time {{e2e_appt_time}}, and choose status Set; leave Market at the prospect's home market until every other field is filled.

## Step 10 @verifies ac-179

In the LEAD / APPOINTMENT window with every other appointment field already filled, use Transfer beside Market, then assert the Market list makes all markets available.

## Step 11 @verifies ac-180

In that Market list after Transfer, select the market whose code is {{e2e_lead_market}} as the last field change before saving, then assert {{e2e_lead_market}} is selected.

## Step 12 @verifies ac-151, ac-172

In the LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}}, save the already populated Set appointment immediately using the round blue Save Info checkmark in the LEAD INFO panel header, then assert APPOINTMENT HISTORY contains a row for {{e2e_appt_date}} and {{e2e_appt_time}} and no additional confirmation prompt or Yes button appears after saving.

## Step 13 @verifies ac-152, ac-153, ac-154, ac-181

On this prospect's LEAD / APPOINTMENT INFO table after saving, inspect the newly added lead row, then assert it displays product {{e2e_product}}, status Set, appointment {{e2e_appt_date}} {{e2e_appt_time}} and {{e2e_lead_market}} in the MARKET column.
