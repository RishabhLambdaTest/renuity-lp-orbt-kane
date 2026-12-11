---
assurance:
  id: t-51
  base: sha256:42658a798a0d8524572c20b28f2fe8a847ba890daa8871c601db4c6d83944a4a
---
# ORBT displays read-only divisions markets and daily slots

> Inspect Slot Availability by division, market, day and slot, including the configured Mad City market, without opening Capacity or Access.

## Step 1

Open https://orbt.dev.renuityhome.com/availability in a browser and reach Slot Availability, signing in with {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted.

## Step 2 @verifies ac-159, ac-160, ac-161, ac-162, ac-163, ac-164, ac-165, ac-166, ac-167

On ORBT Slot Availability, review the division buttons, their displayed markets and days, including the Mad City market {{e2e_orbt_market}}, without opening Capacity or Access; then assert the page is Slot Availability, shows Updated <time> and 'refreshes every 2 min', displays Mad City, West, East, Northeast, HomeOrg and Statewide, lists {{e2e_orbt_market}} under Mad City, shows 7am, 12pm, 3pm and 6pm for every displayed market day with each slot showing a number of openings, Full, Over capacity or No advisor, and the session has not opened either Capacity or Access.
