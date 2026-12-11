---
assurance:
  id: t-18
  base: sha256:a28ddc93473c2414569300bcf5d62b605ff2269d89d6d49f4c7072afa787c04b
---
# Dialing Results exposes modes and totalled call table

> Inspect the four documented Mode options, Agents and date controls, and the table columns and Total row without asserting undocumented changes to the reported data.

## Step 1 @verifies ac-49

Open https://i417tst11.renuityhome.com/, sign in as the automation test user with {{login_user}} and {{login_password}} if needed, then open Call Center > Dialing Results (/callcenter.html) and inspect the Mode selector alongside Agents, Start Date, End Date and Refresh; then assert Mode offers By Result, By Agent, By Call Type and By Queue.

## Step 2 @verifies ac-50

On Call Center > Dialing Results, inspect the call-results table below the report controls; then assert it has Group, # Calls and View columns and a Total row.
