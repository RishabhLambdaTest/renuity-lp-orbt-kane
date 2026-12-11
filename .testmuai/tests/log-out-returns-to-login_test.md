---
assurance:
  id: t-3
  base: sha256:115c2774ca99a954bc9dfda7ac70b7c150b8426e4c2ddbcafe82051b593c2d49
---
# Log Out returns to Login

> From authenticated Start, choose Log Out from the header user menu and observe the login page.

## Step 1

At https://i417tst11.renuityhome.com/, establish a signed-out User Login page using the header's Log Out if the browser is already signed in, then use Continue with Microsoft to sign in with {{login_user}} and {{login_password}}, answer No to Stay signed in?, and reach the Start page at /Start.html.

## Step 2 @verifies ac-8

On the signed-in Start page, choose Log Out from the header's user menu, then assert the login page with its Login heading is shown.
