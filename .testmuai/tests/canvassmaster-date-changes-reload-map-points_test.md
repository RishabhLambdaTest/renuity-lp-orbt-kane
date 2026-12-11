---
assurance:
  id: t-29
  base: sha256:6df59083c8fff393cebf05fe0c17edaa0c0a40b48c37c607d422310e7fabd6f9
---
# CanvassMaster date changes reload map points

> On CanvassMaster Map View change From and To dates and observe whether map points reload, a result the source marks to confirm.

## Step 1

Open https://i417tst11.renuityhome.com/ in the browser.

## Step 2

If signed out, sign in through Continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in?.

## Step 3 @verifies ac-81, ac-82, ac-83

From the LeadPerfection side menu, open CanvassMaster > Map View (/CMMap.html), then assert a map with zoom-in and zoom-out controls is displayed.

## Step 4 @verifies ac-84

On CanvassMaster > Map View, set the From date to {{map_from_date}} and the To date to {{map_to_date}}, with both dates different from the displayed values and From not later than To; then assert the map points reload after the date changes.
