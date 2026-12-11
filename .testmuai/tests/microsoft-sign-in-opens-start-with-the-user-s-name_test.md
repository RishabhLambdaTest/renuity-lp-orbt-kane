---
assurance:
  id: t-1
  base: sha256:c2aa88a73a49ad82ea9a3417467f53f7dcdc8f054fa09895ca75758e7ded681b
---
# Microsoft sign-in opens Start with the user's name

> From the signed-out login page, choose Continue with Microsoft, authenticate with the configured account, decline Stay signed in, and reach Start with the signed-in name shown.

## Step 1 @verifies ac-1, ac-2, ac-3, ac-4

At https://i417tst11.renuityhome.com/, establish the signed-out User Login page: if already signed in, use the header user menu's Log Out action and reopen https://i417tst11.renuityhome.com/; then assert the Login heading, Continue with Microsoft link, and the External contractor section's Email box and Send Email Code button are present.

## Step 2 @verifies ac-5

On the User Login page, continue with Microsoft, then assert the browser is on the sign-in host login.microsoftonline.com.

## Step 3 @verifies ac-6, ac-7

On the Microsoft sign-in page, sign in with {{login_user}} and {{login_password}} and answer No to Stay signed in?, then assert the browser URL path is /Start.html and the Start page header displays the signed-in user's name.
