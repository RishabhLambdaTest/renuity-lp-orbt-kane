---
assurance:
  id: t-30
  base: sha256:71db49505ba9804f647270fefc03c842e39530b1809833ec9c8af0bb1d5b53f4
---
# CanvassMaster map displays date controls and point count

> Inspect the map, From and To date boxes, loaded-point-count key and both zoom controls on CanvassMaster Map View.

## Step 1

Open https://i417tst11.renuityhome.com/ in the browser.

## Step 2

If signed out, sign in through Continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in?.

## Step 3 @verifies ac-81, ac-85, ac-86, ac-87, ac-82, ac-83

From the LeadPerfection side menu, open CanvassMaster > Map View (/CMMap.html) and inspect its map and key, then assert the map, From date box, To date box, a key displaying the number of points loaded, and zoom-in and zoom-out controls are present.
