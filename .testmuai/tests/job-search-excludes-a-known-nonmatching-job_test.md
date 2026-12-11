---
assurance:
  id: t-21
  base: sha256:caf199434860476cd1cc59db0b12516e4fe7c782bb70545111d7677e25535d06
---
# Job Search excludes a known nonmatching job

> Search a known job fixture with a nonmatching last name and prove that the known out-of-class job does not appear in the results.

## Step 1 @verifies ac-55

At https://i417tst11.renuityhome.com/, sign in as the automation user with {{login_user}} and {{login_password}} and reach Production > Job Search (/JobFilters.html), then assert its Search panel offers Last Name, Phone, Job #, Prospect #, Address1, City, and Svc Ticket# boxes.

## Step 2 @verifies ac-56

On Production > Job Search, inspect the results table headings, then assert Select, District, Market, Customer Name, Address1, City, State, Zip, Contract Date, Gross Sale $, Product, Sales Rep Name, Sales Rep Name 2, Job_id, Job Number, Status, Last Modified, and Last Svc Entered are present.

## Step 3 @verifies ac-57

On Production > Job Search, inspect the results row-count selector, then assert it offers 10, 25, 50, 100, and 250.

## Step 4 @verifies ac-58

On Production > Job Search, inspect the Sort By direction controls, then assert Asc and Desc are offered.

## Step 5

On Production > Job Search, search Last Name {{matching_last_name}} using Search >> and store the Job Number of one displayed job whose customer last name is {{matching_last_name}} as known_job_number.

## Step 6 @verifies ac-64

On Production > Job Search, search Last Name {{nonmatching_last_name}} using Search >>, where {{nonmatching_last_name}} differs from {{matching_last_name}}, then assert the job identified by known_job_number is absent from the displayed results.
