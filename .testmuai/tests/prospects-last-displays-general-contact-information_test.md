---
assurance:
  id: t-38
  base: sha256:ab0cd4690b60563a5a873ff434465afd88a5e281afce5612fc84fb9835f58fa1
---
# Prospects Last displays General contact information

> Through Prospects > Last inspect the most recently viewed prospect's General information, leads columns and first phone lookup option.

## Step 1

Open https://i417tst11.renuityhome.com/ in the browser; sign in through Continue with Microsoft using {{login_user}} and {{login_password}}, answering No to Stay signed in if prompted, and reach the Start page.

## Step 2

From Prospects > Search, search Last Name {{matching_last_name}} and open a matching prospect from Search Results so it becomes the most recently viewed prospect.

## Step 3 @verifies ac-106, ac-107, ac-108, ac-109

Navigate to Prospects > Last and open the most recently viewed prospect's Contact Detail; then assert the CONTACT DETAIL heading, the prospect's name and Prospect ID, and tabs General, Overview, Property, Calls, Callbacks, To Do, Nearby, Sales, Notes, Email and Documents are shown.

## Step 4 @verifies ac-111, ac-112, ac-113, ac-114, ac-115

On Contact Detail, inspect the General tab's prospect information; then assert the PROSPECT INFO block shows separate Name, Address and Phone sections and Directions.

## Step 5 @verifies ac-116

On the General tab, inspect the leads table; then assert its column headings include Entry Date, Product, Dispo, Curr Appt, Market, Rank and Script.

## Step 6 @verifies ac-117

On the General tab's Phone section, inspect the phone lookup selector's option order; then assert its first option equals Dial Five9.
