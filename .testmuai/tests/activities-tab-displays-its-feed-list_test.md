---
assurance:
  id: t-6
  base: sha256:400d3aac0a0c10bcdf97dab458afad03f9b8948e778d8da2b2d53be0c5a95154
---
# ACTIVITIES tab displays its feed list

> On Start, choose the ACTIVITIES tab in Feeds and observe that tab's list rather than presuming particular records or a default tab.

## Step 1

Open https://i417tst11.renuityhome.com/ in the browser and reach the LeadPerfection entry page.

## Step 2

If signed out, use Continue with Microsoft and {{login_user}} and {{login_password}}, answer No to Stay signed in?, and reach the Start page.

## Step 3 @verifies ac-11

On the Start page, inspect the statistic tiles for sales, calls, service tickets and leads, then assert the tiles labelled Today's Avg Sale, MTD Sales Volume, Number of Sales Today, # Calls Made Today, Yesterday's Sales Volume, Today's Sales Volume, # Open Service Tickets, Number of Sales Yesterday, # Leads Received This Month and # Leads Received This Week are all present.

## Step 4 @verifies ac-12

On the Start page, inspect its breadcrumb, then assert its first segment is Home.

## Step 5 @verifies ac-13

On the Start page, locate the task summary area, then assert the My Tasks panel is present.

## Step 6 @verifies ac-14

On the Start page, locate the feed area, then assert the Feeds panel is present.

## Step 7 @verifies ac-15

In the Start page Feeds panel, select ACTIVITIES and inspect the resulting feed content, then assert the ACTIVITIES tab's list is shown in the Feeds panel.
