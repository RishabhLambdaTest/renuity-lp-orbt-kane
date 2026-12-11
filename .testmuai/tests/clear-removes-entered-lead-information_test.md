---
assurance:
  id: t-36
  base: sha256:fee44bc2640216cfb3ac521b56d3bb190024e34da5b5580e9aa3305965596045
---
# Clear removes entered lead information

> After entering data on the lead form, Clear empties those entries without submitting.

## Step 1 @verifies ac-98, ac-99, ac-100, ac-101

At https://i417tst11.renuityhome.com/, sign in with {{login_user}} and {{login_password}} and open Prospects > Lead Entry Form (/LeadEntryFormMC.html); inspect the form and its selectors, then assert that First Name, Last Name, CoOwner First, CoOwner Last, Phone Number, Alt Phone, Address, City, State, Zip, Email, Product, Promoter, Source, Sub Source, Appt Date, Appt Time, homeowner consent checkbox and Notes are offered, Product includes Bath, KitCF, KitRef and PatioDr, Source includes BJs, Canvass, Home Show and Malls, and Appt Time offers half-hour slots starting at 7am.

## Step 2 @verifies ac-105

On Prospects > Lead Entry Form, enter {{lead_test_last_name}} in Last Name and choose Bath in Product, then choose Clear and assert the previously entered Last Name and Product values are absent from the form.
