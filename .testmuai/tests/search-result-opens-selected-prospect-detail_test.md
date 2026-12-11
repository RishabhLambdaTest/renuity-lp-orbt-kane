---
assurance:
  id: t-13
  base: sha256:6bc61324272a45bb1f5e767c3c4235a9d347f56650df706195bebb7f8c05a0a4
---
# Search result opens selected prospect detail

> From a returned prospect on Prospects Search, select that row and inspect the resulting Contact Detail page.

## Step 1

At https://i417tst11.renuityhome.com/, establish a signed-in LeadPerfection session with {{login_user}} and {{login_password}} if the user is signed out, then reach the Start page.

## Step 2 @verifies ac-32, ac-33

From the Start page, open Prospects > Search at /FindCust.html and inspect its Search panel, then assert that a Last Name input and a Clear link are present.

## Step 3

In Prospects > Search, search Last Name for {{matching_last_name}} with Go >> and locate a returned prospect row with its displayed name and identifier.

## Step 4 @verifies ac-36

On the Search Results table, select that returned prospect row, then assert the CONTACT DETAIL page opens for the same selected prospect.
