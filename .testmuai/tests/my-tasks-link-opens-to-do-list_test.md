---
assurance:
  id: t-7
  base: sha256:f5641bc5f392a07a4302c554709bb40c81db3ca0b4733e03910e7779aa9a3020
---
# My Tasks link opens To Do List

> On Start, inspect the Past Due dropdown's documented choices and follow See All Records to /todo.html.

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

## Step 7 @verifies ac-16

In the Start page My Tasks panel, inspect the Past Due dropdown choices, then assert Past Due, Open + Recent, All Open, Due w/in 7 Days and Compl w/in 7 Dys are all offered.

## Step 8 @verifies ac-17

From the Start page My Tasks panel, follow See All Records to the To Do List page, then assert the browser URL contains /todo.html.
