---
assurance:
  id: t-15
  base: sha256:508684f8affd75aad029a1f0631d9702cf1413a2830976fc00c321b31c612339
---
# Cold-call search excludes a known nonmatching record

> On Prospects > Cold Call Search, establish a known nonmatching cold-call record and search by another last name to check that the nonmatching record is absent.

## Step 1 @verifies ac-37, ac-38, ac-39

At https://i417tst11.renuityhome.com/, sign in with {{login_user}} and {{login_password}} if needed, then open Prospects > Cold Call Search at /FindCC.html; inspect its Search panel, then assert Phone, Last Name and ID # input boxes, a Clear link and the Search >> button are present.

## Step 2

On Prospects > Cold Call Search, search by {{matching_last_name}} and identify a displayed cold-call record with that last name by its CCD ID#; store its CCD ID# as known_cold_call_id.

## Step 3 @verifies ac-40, ac-41, ac-42, ac-43, ac-45

On the same Cold Call Search page, replace the Last Name query with {{nonmatching_last_name}} and submit Search >>, then assert the results table has CCD ID#, Last Name, First Name, Phone, Address, City, State, Zip and List headings, paging controls, a row count selector and Sort By choices Last Name, First Name, Address and City, and that the previously identified CCD ID# known_cold_call_id is absent from the displayed results.
