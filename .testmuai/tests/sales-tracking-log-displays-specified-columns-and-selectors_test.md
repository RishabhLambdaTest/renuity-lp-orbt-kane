---
assurance:
  id: t-26
  base: sha256:e05b6d96508cb2d2b220d60a068da919f9fc75c94cef34e2457bc4d2327cafcf
---
# Sales Tracking Log displays specified columns and selectors

> Open Sales > Tracking Log and inspect its sale-status and financial columns plus filter, page and row-count selectors without assuming particular rows.

## Step 1 @verifies ac-74

At https://i417tst11.renuityhome.com/, sign in to LeadPerfection if needed with {{login_user}} and {{login_password}} through Continue with Microsoft, then open the Sales side-menu section and assert both Personal Calendar and Tracking Log are listed.

## Step 2 @verifies ac-75

From the Sales menu, open Tracking Log and inspect its Sales Tracking Log table, then assert its column headers include View, Sales Rep(s), Customer, City/State, Contract Date, Product, Status, Gross$, Deposit$, Funded Date, and Good Business.

## Step 3 @verifies ac-76

On the Sales Tracking Log, inspect the list controls above or beside the table, then assert the filter selector, page selector, and row count selector are present.
