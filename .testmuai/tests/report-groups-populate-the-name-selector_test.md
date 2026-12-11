---
assurance:
  id: t-23
  base: sha256:89055d22b53be5ab230e4a13a3c9c2b86d73b3d0b442a7eb0b7af4ec3132be68
---
# Report groups populate the Name selector

> For each documented Group choice on Report Generator, choosing the group populates the Name selector with reports for that group; inspect the report selectors.

## Step 1

At https://i417tst11.renuityhome.com/, sign in to LeadPerfection as the automation test user using {{login_user}} and {{login_password}} and reach the Start page.

## Step 2 @verifies ac-65, ac-66, ac-67, ac-68

From the LeadPerfection Start page, open Reports > Report Generator through the side menu, then assert the page loads with HTTP status 200, remains outside the login page, shows a Name selector, and offers Group options Call Center, General, Letters, Marketing, Production, Sales, and Setup.

## Step 3 @verifies ac-69

On Reports > Report Generator, select each Group option in turn — Call Center, General, Letters, Marketing, Production, Sales, and Setup — then assert the Name selector contains a selectable report after each selection.
