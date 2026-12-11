---
assurance:
  id: t-37
  base: sha256:c48caa55744e7985252fc4baf3d65d46b1715ca9cc03f5553d69947f04dadb24
---
# Saved prospect contact fields remain after reload

> On a prospect approved for changes, edit name, address or phone, save, reload, and inspect the saved field value.

## Step 1

Open https://i417tst11.renuityhome.com/ in the browser; sign in through Continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in if prompted, and reach the Start page.

## Step 2 @verifies ac-106, ac-107, ac-108, ac-109

From the Start page, go to Prospects > Search, find the change-approved prospect by Prospect # {{editable_prospect_id}}, and open its Contact Detail; then assert the CONTACT DETAIL heading, that prospect's name and Prospect ID, and the General, Overview, Property, Calls, Callbacks, To Do, Nearby, Sales, Notes, Email and Documents tabs are shown.

## Step 3

On that prospect's Contact Detail General tab, update the Name, Address and Phone sections to {{updated_contact_name}}, {{updated_contact_address}} and {{updated_contact_phone}}, respectively, and save the changes.

## Step 4 @verifies ac-110

Reload that same prospect's Contact Detail page and inspect its Name, Address and Phone sections; then assert each edited field shows the value submitted for that field: {{updated_contact_name}}, {{updated_contact_address}} and {{updated_contact_phone}}.
