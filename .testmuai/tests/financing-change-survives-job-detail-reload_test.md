---
assurance:
  id: t-43
  base: sha256:3e03334bf63ba3aa7bfaea7722cc1aa2e236954b57f626270f625121d7dd130f
---
# Financing change survives Job Detail reload

> On an authorized mutable job, change the financing value and save; inspect General on the way.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and, if signed out, sign in to LeadPerfection with {{login_user}} and {{login_password}} through Continue with Microsoft, answering No to Stay signed in?.

## Step 2 @verifies ac-133, ac-131, ac-132

From the signed-in Start page, open Production > Last to reach Job Detail, then assert the GENERAL INFORMATION block shows Name, Phone, Email and Address, the tabs are General, Milestone Dates, Service, Payments, To Do, Comments, Notes, Documents, Permits, Commissions, Job Cost, Change Orders, Financing, Email, and Generate Job# is offered.

## Step 3 @verifies ac-134, ac-135

On Job Detail, inspect the General tab, then assert Status and Date are shown and the named sections are Customer Info, Contract, Sales Rep / Commission, Financing, Resources, Additional Products, User Field, Job Sub Tables and Job Reports.

## Step 4

Using Production > Job Search, search Prospect # {{editable_job_prospect_id}} and open the designated job approved for modification.

## Step 5 @verifies ac-136

On that job's Job Detail General tab, set the financing value to {{permitted_financing_value}}, save and reload the same job's detail, then assert its Financing section shows the financing value entered and saved for the selected job.
