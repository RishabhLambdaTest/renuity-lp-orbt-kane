---
assurance:
  id: t-48
  base: sha256:59ed8b08bde6892ee0972316eb269eadffe3875e3d42a968199a06997091f69e
---
# Empty Source and Sub-Source block appointment save

> After confirming an additional lead, leave Source and Sub-Source empty and attempt to save the appointment; observe both highlighted fields and no saved appointment.

## Step 1

Open https://i417tst11.renuityhome.com/ and, if sign-in is required, continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in?; reach the signed-in LeadPerfection site.

## Step 2 @verifies ac-140, ac-141

Open the existing prospect's Contact Detail at https://i417tst11.renuityhome.com/LeadDetail.html?CustID={{e2e_prospect_id}}, then assert Prospect ID: {{e2e_prospect_id}} and the LEAD / APPOINTMENT INFO table are shown.

## Step 3

capture baseline: lead row count in LEAD / APPOINTMENT INFO before choosing Yes

## Step 4 @verifies ac-142, ac-143

From the prospect's LEAD / APPOINTMENT INFO table request Create New Lead on a prospect with a lead within 90 days, then assert the prompt reads 'A lead already exists within the past 90 days. Are you sure you want to create another new lead?' and offers Yes and No.

## Step 5 @verifies ac-144, ac-145

Choose Yes on that prompt, then assert the lead table has exactly one additional row against its baseline and the LEAD / APPOINTMENT window opens.

## Step 6 @verifies ac-146, ac-147, ac-148

Inspect the opened LEAD / APPOINTMENT window's appointment controls, then assert Product, Qty, Sales Rep, Source, Sub-Source, Appointment Dt date box and time list, quick links 10:00am, 2:00pm, 6:00pm and 7:00pm, and status choices Data, Set, Verified, Confirmed and Other appear.

## Step 7 @verifies ac-149, ac-150

Inspect Market in the opened LEAD / APPOINTMENT window, then assert it is automatically filled and cannot be edited.

## Step 8

capture baseline: appointment history row count in the LEAD / APPOINTMENT window before the invalid save

## Step 9 @verifies ac-156, ac-157, ac-158

In this prospect's LEAD / APPOINTMENT window, leave both Source and Sub-Source empty and use Save Info, then assert Source and Sub-Source are each highlighted and APPOINTMENT HISTORY contains zero additional rows compared with its captured baseline.
