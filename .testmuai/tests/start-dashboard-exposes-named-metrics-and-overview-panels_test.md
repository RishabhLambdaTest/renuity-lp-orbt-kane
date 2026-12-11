---
assurance:
  id: t-5
  base: sha256:fb77e1df91a94d41ee84a44d136935291cbf6fe2c1ba92e0f4d77005279091aa
---
# Start dashboard exposes named metrics and overview panels

> As the signed-in automation user, read Start's named statistic tiles, Home breadcrumb, My Tasks panel and Feeds panel without fixing any changing figures.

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
