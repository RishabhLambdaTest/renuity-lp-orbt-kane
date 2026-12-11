---
assurance:
  id: t-39
  base: sha256:bbb2e6ce05421db0771cc5df2d681f387558dfe4713c1259490d24e678308aeb
---
# Contact Detail tabs change content in place

> Choose every named Contact Detail tab and inspect its content without leaving the detail page.

## Step 1

Open https://i417tst11.renuityhome.com/ in the browser; sign in through Continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in if prompted, and reach the Start page.

## Step 2 @verifies ac-106, ac-107, ac-108, ac-109

From Prospects > Search, search Last Name {{matching_last_name}} and open a matching Search Results row's Contact Detail; then assert the CONTACT DETAIL heading, selected prospect name and Prospect ID, and tabs General, Overview, Property, Calls, Callbacks, To Do, Nearby, Sales, Notes, Email and Documents are shown.

## Step 3 @verifies ac-118, ac-119

On that prospect's Contact Detail, visit General, Overview, Property, Calls, Callbacks, To Do, Nearby, Sales, Notes, Email and Documents one at a time; then assert each chosen tab displays its own content and the browser remains on that same prospect's Contact Detail page throughout.
