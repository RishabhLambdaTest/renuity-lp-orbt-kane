---
assurance:
  id: t-35
  base: sha256:f0c3c8d906d98fb9000884f4fa01ccb216233fb399f5d4e0c05692fcdee334c6
---
# Empty lead entry shows validation without creating a lead

> An empty submission shows validation messages without creating a lead.

## Step 1 @verifies ac-98, ac-99, ac-100, ac-101

At https://i417tst11.renuityhome.com/, sign in with {{login_user}} and {{login_password}} and open Prospects > Lead Entry Form (/LeadEntryFormMC.html); inspect the untouched form and its selectors, then assert that First Name, Last Name, CoOwner First, CoOwner Last, Phone Number, Alt Phone, Address, City, State, Zip, Email, Product, Promoter, Source, Sub Source, Appt Date, Appt Time, homeowner consent checkbox and Notes are offered, Product includes Bath, KitCF, KitRef and PatioDr, Source includes BJs, Canvass, Home Show and Malls, and Appt Time offers half-hour slots starting at 7am.

## Step 2 @verifies ac-103, ac-104

On Prospects > Lead Entry Form, ensure all entered values are empty and submit the empty form; inspect the resulting form and its own network traffic, then assert validation messages are shown and no new lead is attributable to the empty submission.
