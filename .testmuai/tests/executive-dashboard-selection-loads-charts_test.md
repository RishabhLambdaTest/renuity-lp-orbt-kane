---
assurance:
  id: t-25
  base: sha256:955a6c5c12011baad5c3373516dc3c6233b4fff802ebc9aba224f4ad8213f91b
---
# Executive dashboard selection loads charts

> From the Executive dashboard selector, choose another numbered dashboard and inspect the resulting charts; also inspect the selector's documented options.

## Step 1

At https://i417tst11.renuityhome.com/, sign in to LeadPerfection as the automation test user using {{login_user}} and {{login_password}} and reach the Start page.

## Step 2 @verifies ac-65, ac-66, ac-72

From the LeadPerfection Start page, open Reports > Dashboards > Executive through the side menu, then assert the page loads with HTTP status 200, remains outside the login page, and its dashboard selector offers 1 Call Center Dashboard, 2 Production Dashboard, 3 Executive Dashboard, 4 Setter Goals, 5 Map, Gallery, and Slideshow.

## Step 3 @verifies ac-73

On Reports > Dashboards > Executive, choose each other numbered dashboard in turn — 1 Call Center Dashboard, 2 Production Dashboard, 4 Setter Goals, and 5 Map — then assert charts for the newly selected numbered dashboard load after each choice.
