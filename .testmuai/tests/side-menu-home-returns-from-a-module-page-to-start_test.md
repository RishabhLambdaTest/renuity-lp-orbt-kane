---
assurance:
  id: t-10
  base: sha256:24871cbfe79e8c835210d9e7a34b7f38d57397cc54634d2273ef20870ecea991
---
# Side-menu Home returns from a module page to Start

> From an observed module destination, choose the menu Home link and reach Start.

## Step 1

At https://i417tst11.renuityhome.com/, reach the signed-in LeadPerfection Start page as the automation user; if signed out, use Continue with Microsoft, sign in with {{login_user}} and {{login_password}}, and answer No to Stay signed in?.

## Step 2

From the signed-in LeadPerfection Start page, open Prospects > Search from the side menu to reach a module destination.

## Step 3 @verifies ac-18, ac-19

On the Prospects Search page, use Show side bar to open the side menu, then assert it is open and lists Prospects, Sales, Call Center, Production, Marketing, Reports, Setup, Security, CanvassMaster and Home.

## Step 4 @verifies ac-31

From the open side menu on the Prospects Search page, choose Home, then assert the browser is on the Start page with a URL containing /Start.html.
