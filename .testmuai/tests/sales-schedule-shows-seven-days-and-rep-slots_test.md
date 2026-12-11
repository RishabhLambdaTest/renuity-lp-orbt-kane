---
assurance:
  id: t-42
  base: sha256:22d3cae1b4f11030f83252d4adde3e6dc61ebc96109905dc10787de9cccc1123
---
# Sales Schedule shows seven days and rep slots

> Observe seven day columns from selected date and rep/slot/transfer headings without modifying schedule.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection entry page.

## Step 2

If not already signed in, sign in to LeadPerfection using {{login_user}} and {{login_password}} and reach the Start page.

## Step 3 @verifies ac-120

From the Sales menu, open Schedule (/SalesSched.html), read the currently selected date in its date box and inspect the schedule grid, then assert exactly seven day columns appear starting on that selected date.

## Step 4 @verifies ac-121

On Sales > Schedule, inspect the grid's rep and slot headings, then assert Sales Rep Name, M, A, LA, E, and Transfer are present.
