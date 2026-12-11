---
assurance:
  id: t-14
  base: sha256:c3e913f585cdc6305a4bbbbe98a6fb823bc9d99e04fef2ca04233039264fbad5
---
# Cold-call last-name search returns matching records

> On Prospects > Cold Call Search, search for a known cold-call last name and check the membership of displayed records, not merely that a table appears.

## Step 1 @verifies ac-37, ac-38, ac-39

At https://i417tst11.renuityhome.com/, sign in with {{login_user}} and {{login_password}} if needed, then open Prospects > Cold Call Search at /FindCC.html; inspect the Search panel, then assert Phone, Last Name and ID # input boxes, a Clear link and the Search >> button are present.

## Step 2 @verifies ac-40, ac-41, ac-42, ac-43, ac-44

On Prospects > Cold Call Search, search the Last Name box for {{matching_last_name}} with Search >>, then assert the results table has CCD ID#, Last Name, First Name, Phone, Address, City, State, Zip and List headings, paging controls, a row count selector and Sort By choices Last Name, First Name, Address and City, and every displayed cold-call row's Last Name matches {{matching_last_name}}.
