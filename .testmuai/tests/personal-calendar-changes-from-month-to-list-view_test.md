---
assurance:
  id: t-28
  base: sha256:f47fddcd03f861ef2f35fc9fc8f2677e307c3c9f2bfaac43c85b5ee92071bd91
---
# Personal Calendar changes from month to list view

> Open Sales > Personal Calendar and choose LIST to observe the separate proposed list-view outcome.

## Step 1 @verifies ac-74

At https://i417tst11.renuityhome.com/, sign in to LeadPerfection if needed with {{login_user}} and {{login_password}} through Continue with Microsoft, then open the Sales side-menu section and assert both Personal Calendar and Tracking Log are listed.

## Step 2 @verifies ac-77

From the Sales menu, open Personal Calendar and inspect the month grid, then assert its day columns read SUN, MON, TUE, WED, THU, FRI, SAT.

## Step 3 @verifies ac-78

On the Personal Calendar month grid, inspect its view and navigation buttons, then assert OPTIONS, TODAY, CALENDAR, WEEK, and LIST are present.

## Step 4

capture baseline: Personal Calendar view mode (month view)

## Step 5 @verifies ac-80

On the Personal Calendar in month view, choose LIST, then assert the calendar displays list view instead of the captured month view.
