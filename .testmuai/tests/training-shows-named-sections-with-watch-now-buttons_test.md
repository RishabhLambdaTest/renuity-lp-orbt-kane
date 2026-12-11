---
assurance:
  id: t-33
  base: sha256:5b98cc765e08a98126b06f7c7715630aeb19cc92ba16393a48033fbf0a74032e
---
# Training shows named sections with Watch Now buttons

> From the signed-in Security menu, inspect the LeadPerfection Training page's named sections and Watch Now affordance for each without invoking video playback.

## Step 1

At https://i417tst11.renuityhome.com/, establish the automation test user's signed-in session using {{login_user}} and {{login_password}} through Continue with Microsoft if the User Login page appears, answering No to Stay signed in? when prompted.

## Step 2 @verifies ac-89, ac-90

From the signed-in LeadPerfection Security menu, open Training at /training.html, then assert its menu navigation returns HTTP 200 and the page has not returned to the login page.

## Step 3 @verifies ac-97

On Security > Training, inspect the page heading without starting a video, then assert LeadPerfection Training is shown.

## Step 4 @verifies ac-96

On Security > Training, inspect the Leads and Appointments, Appointment Setter, and Routine Maintenance sections without starting a video, then assert each named section displays its own Watch Now button.
