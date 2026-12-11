---
assurance:
  id: t-2
  base: sha256:9f738003659cc7c6a6db6b4cecdd3474d291568ab296e6a39175885fa3f16e76
---
# Signed-out entry displays both offered login routes

> Access the stated entry URL in a signed-out state and observe the Login heading, Microsoft link, and external-contractor email-code controls without submitting an email code.

## Step 1 @verifies ac-1, ac-2, ac-3, ac-4

At https://i417tst11.renuityhome.com/, establish the signed-out User Login page: if already signed in, use the header user menu's Log Out action and reopen https://i417tst11.renuityhome.com/; then assert the Login heading, Continue with Microsoft link, and the External contractor section's Email box and Send Email Code button are present.
