---
assurance:
  id: t-67
  base: sha256:522d9de5aa77cfba82f2610ccd7d620946c7632fab1b3f0a3c17651be209b24a
---
# ORBT displays read-only divisions markets and daily slots

> Inspect Slot Availability by division {{e2e_orbt_division}}, market {{e2e_orbt_market}}, day and slot; staying on Availability without opening Capacity or Access is tester procedure only, not an availability assertion.

## Step 1

Open https://orbt.dev.renuityhome.com/availability in a browser and reach Slot Availability, signing in with {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted; stay on Availability without opening Capacity or Access.

## Step 2 @verifies ac-161

On ORBT Availability, inspect the page heading, then assert it displays Slot Availability.

## Step 3 @verifies ac-162, ac-163

On ORBT Slot Availability, inspect the update information, then assert it shows an Updated time and says 'refreshes every 2 min'.

## Step 4 @verifies ac-164, ac-184

On ORBT Slot Availability, inspect the division buttons and the markets under {{e2e_orbt_division}}, then assert the buttons display Mad City, West, East, Northeast, HomeOrg and Statewide and {{e2e_orbt_division}} includes {{e2e_orbt_market}}.

## Step 5 @verifies ac-166, ac-167

On ORBT Slot Availability, inspect each displayed market day and its slots, then assert every displayed market day has 7am, 12pm, 3pm and 6pm and each slot shows a number of openings, Full, Over capacity or No advisor.
