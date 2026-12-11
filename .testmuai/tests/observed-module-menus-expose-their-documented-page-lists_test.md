---
assurance:
  id: t-8
  base: sha256:7445979bfd07d704409e5a1eafa159b7a86d0f8b829769846e19c90a523f7431
---
# Observed module menus expose their documented page lists

> For the signed-in automation user, check the documented page or submenu inventory under each of the nine modules.

## Step 1

At https://i417tst11.renuityhome.com/, reach the signed-in LeadPerfection Start page as the automation user; if signed out, use Continue with Microsoft, sign in with {{login_user}} and {{login_password}}, and answer No to Stay signed in?.

## Step 2 @verifies ac-18, ac-19

On the LeadPerfection Start page, use Show side bar to open the side menu, then assert it is open and lists Prospects, Sales, Call Center, Production, Marketing, Reports, Setup, Security, CanvassMaster and Home.

## Step 3 @verifies ac-20, ac-29

In the open side menu, expand Security, then assert the expanded module displays pages including User Access and lists User Access, Tables, Setup Table Detail, Users, Menus, SubMenus, Lvl3Menu, SQL Jobs, SQL Job Detail, Employees, Export, Import Setup, Passwords, Security Log, IP WhiteList, Hours Schedule, Hours of Operation, S3 Bucket Rights, Training, Notification History, Source API Access, Post Endpoints and SMS Registration.

## Step 4 @verifies ac-21

In the side menu, expand Setup, then assert its submenus include Global, Customer, Territory, Job, Call Mgmt, Milestone, Query, Mail, Conversion, Next Actions and My Home Renovator.

## Step 5 @verifies ac-22

In the side menu, expand Production, then assert its entries include Job Search, Milestone Grid, Last, Production Calendar, Service Calendar, Document Manager, Accounting, Balances Due, Scheduling, S3 Browser, Images to Process, My Actions, Service Grid and Installer Acknowledgements.

## Step 6 @verifies ac-23

In the side menu, expand Call Center, then assert its entries include Detail, Overview, Issue, Forward Look, Inbound Leads, Dialing Results, Pipeline, Dial Control, Hours Worked, Callbacks, Appt Calendar, Appt Schedule, Cold Call Lists, Confirmation Summary, Cold Call Targets and Inbound Queue List.

## Step 7 @verifies ac-24

In the side menu, expand Marketing, then assert its entries include ValCodes, Maps, Zipcode Mgmt, Time Schedule, Import DNC List, Event Hours, Source Overview, Source Specific, Offers, Lists, Creatives, Val Code Costs, Email Server, Direct Mail, Marketing Cost Categories, Marketing Cost Detail and My Time Schedule.

## Step 8 @verifies ac-25

In the side menu, expand Prospects, then assert its pages include Search, Last, To Do List, Fast Entry, Cold Call Search and Lead Entry Form.

## Step 9 @verifies ac-26

In the side menu, expand Sales, then assert its pages include Schedule, Assignment, Presentation, Tracking Log, Personal Calendar, Sale Differences, Assignment ANR and Assignment V2.

## Step 10 @verifies ac-27

In the side menu, expand Reports, then assert its entries include Report Generator, Report Archive, Report Scheduler, Report Schedule Times, Result Graph and Dashboards.

## Step 11 @verifies ac-28

In the side menu, expand CanvassMaster, then assert its entries include Map View, Canvass Points, Canvass Devices, Canvassers, Canvass Teams and Product Needs.
