---
assurance:
  id: t-40
  base: sha256:0d2f505c1a7563ae9b76d772c82e11c0cc8bddac274807075597d6e1d05f8b07
---
# Assignment grid and hide controls are visible

> Observe assignment grid headings and the two hide checkboxes without changing appointment data.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection entry page.

## Step 2

If not already signed in, sign in to LeadPerfection using {{login_user}} and {{login_password}} and reach the Start page.

## Step 3 @verifies ac-122

From the Sales menu, open Assignment (/Assignment.html) and inspect the appointment grid, then assert its headings include Unassigned Appointments, Morning, Afternoon, Late Afternoon, Evening, and Sales Rep.

## Step 4 @verifies ac-123

On Sales > Assignment, inspect the page's visibility controls, then assert Hide Off Sched and Hide Custom Notes checkboxes are present.
