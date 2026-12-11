---
assurance:
  id: t-11
  base: sha256:e3f0f6db85293e8cbd8418297a5aaf764cd614aec59311948901cf890ae80e6f
---
# Prospects Search returns last-name matches

> Submit a known matching Last Name in Prospects Search and observe matching prospects in Search Results.

## Step 1

At https://i417tst11.renuityhome.com/, establish a signed-in LeadPerfection session with {{login_user}} and {{login_password}} if the user is signed out, then reach the Start page.

## Step 2 @verifies ac-32, ac-33

From the Start page, open Prospects > Search at /FindCust.html and inspect its Search panel, then assert that a Last Name input and a Clear link are present.

## Step 3 @verifies ac-34

In Prospects > Search, enter {{matching_last_name}} in Last Name and submit with Go >>, then assert Search Results contains at least one prospect row and every displayed prospect last name matches {{matching_last_name}}.
