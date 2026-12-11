---
assurance:
  id: t-44
  base: sha256:e3b62ca3ae945664ef55bed5bb70e61526b9817d52446a76bb4fc790a4e0476f
---
# Contract change survives Job Detail reload

> On an authorized mutable job, change a contract value and save.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and, if signed out, sign in to LeadPerfection with {{login_user}} and {{login_password}} through Continue with Microsoft, answering No to Stay signed in?.

## Step 2 @verifies ac-131, ac-132

From the signed-in Start page use Production > Job Search, search Prospect # {{editable_job_prospect_id}} and open the job approved for modification, then assert Job Detail shows tabs General, Milestone Dates, Service, Payments, To Do, Comments, Notes, Documents, Permits, Commissions, Job Cost, Change Orders, Financing, Email and offers Generate Job#.

## Step 3 @verifies ac-137

On the selected job's Job Detail General tab, set the contract value to {{permitted_contract_value}}, save and reload that same job's detail, then assert its Contract section shows the contract value entered and saved for the selected job.
