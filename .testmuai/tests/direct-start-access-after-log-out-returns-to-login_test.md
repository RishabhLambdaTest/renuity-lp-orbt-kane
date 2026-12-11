---
assurance:
  id: t-4
  base: sha256:000093963e74a6f7c7ae284c7439a5d2fbc13241022f111cc900ebe5b1759300
---
# Direct Start access after Log Out returns to Login

> After signing in and choosing Log Out, directly open /Start.html; the login page appears instead of authenticated Start.

## Step 1

At https://i417tst11.renuityhome.com/, establish a signed-out User Login page using the header's Log Out if the browser is already signed in, then use Continue with Microsoft to sign in with {{login_user}} and {{login_password}}, answer No to Stay signed in?, and reach the Start page at /Start.html.

## Step 2 @verifies ac-8

On the signed-in Start page, choose Log Out from the header's user menu, then assert the login page with its Login heading is shown.

## Step 3 @verifies ac-9, ac-10

In the same browser after Log Out, directly open https://i417tst11.renuityhome.com/Start.html, then assert the login page with its Login heading is shown and the authenticated Start page is not shown.
