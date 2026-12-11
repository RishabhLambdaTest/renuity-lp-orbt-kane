---
assurance:
  id: t-41
  base: sha256:ad43b6a9533fe4aeb265d396839cfd23ba2b641576172504c3539efcf710e3c2
---
# Presentation result structure and totals are visible

> Observe Presentation result headings, sort choices, available buttons and both totals without sending email or editing.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection entry page.

## Step 2

If not already signed in, sign in to LeadPerfection using {{login_user}} and {{login_password}} and reach the Start page.

## Step 3 @verifies ac-126

From the Sales menu, open Presentation (/Present.html) and inspect Sort By, then assert its options include Sales Rep, Appt Time, Dispo, and Status.

## Step 4 @verifies ac-127

On Sales > Presentation, inspect the results table, then assert Edit, Sales Rep, District, Customer, Disposition, Follow Up, Email, and Status column headings are present.

## Step 5 @verifies ac-128

On Sales > Presentation, inspect the result summary, then assert appointment totals are displayed.

## Step 6 @verifies ac-129

On Sales > Presentation, inspect the result summary, then assert sales totals are displayed.

## Step 7 @verifies ac-130

On Sales > Presentation, inspect the page actions without activating them, then assert Refresh, Email All, Edit, and Email buttons are present.
