---
assurance:
  id: t-27
  base: sha256:8338155bef69cc8127fcaf4fa88ce09ecac4026f5060b9fb0507066f1dd28bdd
---
# Personal Calendar changes from month to week view

> Open Sales > Personal Calendar in its stated month view and choose WEEK to observe the proposed view change.

## Step 1 @verifies ac-74

At https://i417tst11.renuityhome.com/, sign in to LeadPerfection if needed with {{login_user}} and {{login_password}} through Continue with Microsoft, then open the Sales side-menu section and assert both Personal Calendar and Tracking Log are listed.

## Step 2 @verifies ac-77

From the Sales menu, open Personal Calendar and inspect the month grid, then assert its day columns read SUN, MON, TUE, WED, THU, FRI, SAT.

## Step 3 @verifies ac-78

On the Personal Calendar month grid, inspect its view and navigation buttons, then assert OPTIONS, TODAY, CALENDAR, WEEK, and LIST are present.

## Step 4

capture baseline: Personal Calendar view mode (month view)

## Step 5 @verifies ac-79

On the Personal Calendar in month view, choose WEEK, then assert the calendar displays week view instead of the captured month view.
