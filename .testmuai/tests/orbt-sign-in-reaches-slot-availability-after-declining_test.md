---
assurance:
  id: t-46
  base: sha256:98efba1917a583c3c1afa55b5681da13c6cb410b8b2cab30fa75485dbb21349f
---
# ORBT sign-in reaches Slot Availability after declining persistent sign-in

> Sign in directly to ORBT using configured credentials, answer No to Stay signed in, and reach the read-only Slot Availability page without invoking the LeadPerfection-only Continue with Microsoft route.

## Step 1

Open https://orbt.dev.renuityhome.com/availability in a signed-out browser session and reach the ORBT sign-in flow.

## Step 2 @verifies ac-139

In the ORBT sign-in flow, sign in with {{login_user}} and {{login_password}} without selecting the LeadPerfection-only Continue with Microsoft route; answer No to "Stay signed in?", then assert the Slot Availability page is displayed.
