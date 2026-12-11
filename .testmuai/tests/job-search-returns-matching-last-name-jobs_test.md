---
assurance:
  id: t-20
  base: sha256:d96e7dc97c0e52b9f6f02e0d9e22809458c4f6b0db2bc10ba94010f5737df802
---
# Job Search returns matching last-name jobs

> Search Job Search by a fixture last name and establish that displayed jobs match that name; inspect the observed result structure and controls.

## Step 1 @verifies ac-55

At https://i417tst11.renuityhome.com/, sign in as the automation user with {{login_user}} and {{login_password}} and reach Production > Job Search (/JobFilters.html), then assert its Search panel offers Last Name, Phone, Job #, Prospect #, Address1, City, and Svc Ticket# boxes.

## Step 2 @verifies ac-56

On Production > Job Search, inspect the results table headings, then assert Select, District, Market, Customer Name, Address1, City, State, Zip, Contract Date, Gross Sale $, Product, Sales Rep Name, Sales Rep Name 2, Job_id, Job Number, Status, Last Modified, and Last Svc Entered are present.

## Step 3 @verifies ac-57

On Production > Job Search, inspect the results row-count selector, then assert it offers 10, 25, 50, 100, and 250.

## Step 4 @verifies ac-58

On Production > Job Search, inspect the Sort By direction controls, then assert Asc and Desc are offered.

## Step 5 @verifies ac-63

On Production > Job Search, search Last Name {{matching_last_name}} using Search >>, then assert at least one job is listed and every displayed job's customer last name matches {{matching_last_name}}.
