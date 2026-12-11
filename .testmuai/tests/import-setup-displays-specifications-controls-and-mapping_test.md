---
assurance:
  id: t-32
  base: sha256:9d86accf0b2dbea3330de8e7a0b38f42b5764bc1f65d674912be82992489b087
---
# Import Setup displays specifications controls and mapping headings

> From the signed-in Security menu, inspect the Spec selector, Show/Hide InQ, Test and Add New affordances and the field mapping column headings without invoking import or data-changing actions.

## Step 1

At https://i417tst11.renuityhome.com/, establish the automation test user's signed-in session using {{login_user}} and {{login_password}} through Continue with Microsoft if the User Login page appears, answering No to Stay signed in? when prompted.

## Step 2 @verifies ac-89, ac-90

From the signed-in LeadPerfection Security menu, open Import Setup at /importsetup.html, then assert its menu navigation returns HTTP 200 and the page has not returned to the login page.

## Step 3 @verifies ac-91, ac-92, ac-93, ac-94

On Security > Import Setup, inspect the configuration controls without invoking them, then assert the Spec selector, Show/Hide InQ control, Test button, and Add New button are present.

## Step 4 @verifies ac-95

On Security > Import Setup, inspect the field mapping table without editing it, then assert each column heading Edit, ID, Field Name, Field Type, and Value is visible.
