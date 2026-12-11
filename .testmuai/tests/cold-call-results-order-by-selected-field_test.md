---
assurance:
  id: t-16
  base: sha256:6840fe1127ce6a506b0c34567bfe0d14cc5fa88224227fe5ae9e147ba0e1b32c
---
# Cold-call results order by selected field

> On the cold-call results, choose each documented Sort By field and check that visible records are ordered by the selected field, without presuming an ascending or descending default.

## Step 1 @verifies ac-37, ac-38, ac-39

At https://i417tst11.renuityhome.com/, sign in with {{login_user}} and {{login_password}} if needed, then open Prospects > Cold Call Search at /FindCC.html; inspect its Search panel, then assert Phone, Last Name and ID # input boxes, a Clear link and the Search >> button are present.

## Step 2 @verifies ac-40, ac-41, ac-42, ac-43

On Prospects > Cold Call Search, bring up cold-call results containing at least two visible records with distinct Last Name, First Name, Address or City values, then assert the table has CCD ID#, Last Name, First Name, Phone, Address, City, State, Zip and List headings, paging controls, a row count selector and Sort By choices Last Name, First Name, Address and City.

## Step 3 @verifies ac-46

On the cold-call results table, choose each Sort By option — Last Name, First Name, Address and City — with at least two visible distinct values for the chosen field, then assert that for each chosen field adjacent visible results follow one consistent ascending or descending order by that field.
