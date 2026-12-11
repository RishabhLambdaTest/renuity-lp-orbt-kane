---
assurance:
  id: t-17
  base: sha256:01107ee412048c87d7b743599e52381b077dab3b8bfe9fa6d5e11bc1cb459ffc
---
# Forward Look shows thirteen days and reloads for another market

> Inspect the 13-day availability grid and legend, then check the unconfirmed market-change reload for another available market.

## Step 1 @verifies ac-47

Open https://i417tst11.renuityhome.com/, sign in as the automation test user with {{login_user}} and {{login_password}} if needed, then open Call Center > Forward Look (/Forwardlook.html) and inspect its time-slot grid; then assert the grid covers the next 13 days.

## Step 2 @verifies ac-48

On Call Center > Forward Look, inspect the availability legend beside the time-slot grid; then assert it shows Not Available, Available and Can Overbook.

## Step 3 @verifies ac-54

On Call Center > Forward Look, select a different available option in Market and observe the grid and its browser network activity; then assert the Forward Look grid reloads for the newly selected Market.
