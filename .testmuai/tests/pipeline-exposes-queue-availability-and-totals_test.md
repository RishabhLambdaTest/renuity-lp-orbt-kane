---
assurance:
  id: t-19
  base: sha256:0624354c352311916f9b47f7824c0e9e4a71288e5df32b6df2597d2311051bd0
---
# Pipeline exposes queue availability and totals

> Inspect the Filter and Toggle View controls and the queue pipeline table and Totals row, without assuming what applying a filter or toggling changes.

## Step 1 @verifies ac-51

Open https://i417tst11.renuityhome.com/, sign in as the automation test user with {{login_user}} and {{login_password}} if needed, then open Call Center > Pipeline (/pipeline.html), locate Filter and Toggle View, and inspect the queue table; then assert it has Queue, # Leads, Available To Call and View columns and a Totals row.
