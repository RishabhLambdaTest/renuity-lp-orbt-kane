---
assurance:
  id: t-34
  base: sha256:8f0ffe55e8179fbc54f7fd450d9c4c65696e700bfe9f8e0732ed7ad485159c09
---
# Completed lead entry creates a lead for an appointment request

> Use suitable test lead data and an appointment request to submit the form and establish that a lead is created; required-field details are not documented.

## Step 1 @verifies ac-98, ac-99, ac-100, ac-101

At https://i417tst11.renuityhome.com/, sign in as the automation test user with {{login_user}} and {{login_password}}, and open Prospects > Lead Entry Form (/LeadEntryFormMC.html); inspect the form and its selectors, then assert that First Name, Last Name, CoOwner First, CoOwner Last, Phone Number, Alt Phone, Address, City, State, Zip, Email, Product, Promoter, Source, Sub Source, Appt Date, Appt Time, homeowner consent checkbox and Notes are offered, Product includes Bath, KitCF, KitRef and PatioDr, Source includes BJs, Canvass, Home Show and Malls, and Appt Time offers half-hour slots starting at 7am.

## Step 2

On Prospects > Lead Entry Form, complete the required fields using the authorized unique {{lead_test_data}} fixture (including {{lead_test_last_name}}), select a product, source and available appointment date/time from the documented controls, and submit the lead request.

## Step 3 @verifies ac-102

In Prospects > Search, find the submitted {{lead_test_last_name}} record, open its Contact Detail General tab and inspect its leads table, then assert a lead corresponding to the submitted lead and appointment request exists.
