---
assurance:
  id: t-31
  base: sha256:07566fbcfdb8bd03fec88ecbe8c7ee2958ad2b59c0d543f2df6864d719e9857b
---
# Marketing map displays recent leads source key

> Inspect Marketing's recent-leads-by-source map and both zoom controls.

## Step 1

Open https://i417tst11.renuityhome.com/ in the browser.

## Step 2

If signed out, sign in through Continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in?.

## Step 3 @verifies ac-81, ac-82, ac-83, ac-88

From the LeadPerfection side menu, open Marketing > Maps (/cmmap.html), then assert the map and its zoom-in and zoom-out controls are displayed and the map key reads "Last 100 Leads by Source".
