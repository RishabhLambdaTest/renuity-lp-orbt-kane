---
assurance:
  id: t-22
  base: sha256:6793e11ab7f681d4fe8ef6e9dcba3000c6fbbb858b6e3c5e136e9ce650ff16a5
---
# Milestone Grid exposes progress columns and entries options

> Open Milestone Grid and inspect its recorded entry-count options and progress columns.

## Step 1 @verifies ac-59

At https://i417tst11.renuityhome.com/, sign in as the automation user with {{login_user}} and {{login_password}} and reach Production > Milestone Grid (/MilestoneGrid.html), then assert Show entries offers 100, 250, 500, and All.

## Step 2 @verifies ac-60

On Production > Milestone Grid, inspect the progress table headings, then assert Customer Information, Job Number, Market, Contract Date, Product/Vendor, Sales Rep(s), Installer(s), Job Status, Contract Amount, Financing, Measure, Ordered, Permit Applied, Ship, and Receive headings are present.
