---
assurance:
  id: t-12
  base: sha256:fc786187f2edd0467844c7f53f2e3b1a7db9e023a39ca22b9f317df4e39e9cbc
---
# Prospects Search excludes a nonmatching last name

> Submit a known nonmatching Last Name and observe an empty results list or a no-results message, without showing a matching prospect.

## Step 1

At https://i417tst11.renuityhome.com/, establish a signed-in LeadPerfection session with {{login_user}} and {{login_password}} if the user is signed out, then reach the Start page.

## Step 2 @verifies ac-32, ac-33

From the Start page, open Prospects > Search at /FindCust.html and inspect its Search panel, then assert that a Last Name input and a Clear link are present.

## Step 3 @verifies ac-35

In Prospects > Search, enter the known nonmatching last name {{nonmatching_last_name}} and submit with Go >>, then assert Search Results contains no prospect result row.
