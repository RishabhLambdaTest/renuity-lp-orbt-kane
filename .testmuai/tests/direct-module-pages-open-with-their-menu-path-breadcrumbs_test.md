---
assurance:
  id: t-9
  base: sha256:10ac9f59581fc1352a4e6ae5602c65d53c67c35fe1d477a80d5b465f402e0209
---
# Direct module pages open with their menu-path breadcrumbs

> Select one directly listed page per module and inspect the resulting breadcrumb, without using nested Setup or Reports submenus.

## Step 1

At https://i417tst11.renuityhome.com/, reach the signed-in LeadPerfection Start page as the automation user; if signed out, use Continue with Microsoft, sign in with {{login_user}} and {{login_password}}, and answer No to Stay signed in?.

## Step 2 @verifies ac-18, ac-19

On the LeadPerfection Start page, use Show side bar to open the side menu, then assert it is open and lists Prospects, Sales, Call Center, Production, Marketing, Reports, Setup, Security, CanvassMaster and Home.

## Step 3 @verifies ac-30

From the side menu, expand Prospects and open Search, then assert the opened Search page has a Home > Prospects > Search breadcrumb.

## Step 4 @verifies ac-30

From the side menu, expand Sales and open Schedule, then assert the opened Schedule page has a Home > Sales > Schedule breadcrumb.

## Step 5 @verifies ac-30

From the side menu, expand Call Center and open Detail, then assert the opened Detail page has a Home > Call Center > Detail breadcrumb.

## Step 6 @verifies ac-30

From the side menu, expand Production and open Job Search, then assert the opened Job Search page has a Home > Production > Job Search breadcrumb.

## Step 7 @verifies ac-30

From the side menu, expand Marketing and open Maps, then assert the opened Maps page has a Home > Marketing > Maps breadcrumb.

## Step 8 @verifies ac-30

From the side menu, expand Reports and open Report Generator, then assert the opened Report Generator page has a Home > Reports > Report Generator breadcrumb.

## Step 9 @verifies ac-30

From the side menu, expand Security and open User Access, then assert the opened User Access page has a Home > Security > User Access breadcrumb.

## Step 10 @verifies ac-30

From the side menu, expand CanvassMaster and open Map View, then assert the opened Map View page has a Home > CanvassMaster > Map View breadcrumb.
