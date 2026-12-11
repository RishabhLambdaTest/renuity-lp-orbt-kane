---
assurance:
  id: t-24
  base: sha256:dd0fdd2d8bd56fe764d89747889adcf3041a85379d141733cc88bc48424c73c7
---
# Selected report exposes parameters and a run affordance

> After choosing a Group and a report listed in Name, show the chosen report's parameters and an available way to run it without executing the report.

## Step 1

At https://i417tst11.renuityhome.com/, sign in to LeadPerfection as the automation test user using {{login_user}} and {{login_password}} and reach the Start page.

## Step 2 @verifies ac-65, ac-66, ac-67, ac-68

From the LeadPerfection Start page, open Reports > Report Generator through the side menu, then assert the page loads with HTTP status 200, remains outside the login page, has a Name selector, and offers Group options Call Center, General, Letters, Marketing, Production, Sales, and Setup.

## Step 3 @verifies ac-69

On Reports > Report Generator, choose Call Center in the Group selector, then assert the Name selector contains at least one selectable report.

## Step 4 @verifies ac-70, ac-71

From the reports offered in the Name selector for Call Center, choose a report without running it, then assert the chosen report's parameters and an available way to run it are shown.
