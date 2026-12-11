# LeadPerfection (Renuity test environment) requirements

Source: a read-only walk of https://i417tst11.renuityhome.com on 10 December 2026, signed in as the automation test user. Every statement below describes something seen on the page unless it is marked "to confirm".

## How to read this document

- Each `##` heading is one feature. Each bullet is one requirement.
- **[READ]** requirements only open pages, read them, or change an on-screen filter. They are safe to run at any time.
- **[CHANGES DATA]** requirements create, save, send, upload or delete something. Run them only on data that may be changed. Their expected results were not exercised during the walk and are marked "to confirm".
- Sign-in values come from variables: `{{login_user}}` and `{{login_password}}`.
- Entry URL: https://i417tst11.renuityhome.com/
- Customer names, phone numbers and record counts change from day to day. Tests should check that lists, columns and controls are present, not that a specific record or count appears, unless the requirement says otherwise.

## 1. Sign in and sign out

- [READ] Opening the entry URL while signed out shows the User Login page with the heading "Login".
- [READ] The login page offers a "Continue with Microsoft" link, and an "External contractor" section with an Email box and a "Send Email Code" button.
- [READ] Choosing "Continue with Microsoft" opens the Microsoft sign-in page on login.microsoftonline.com.
- [READ] Signing in there with `{{login_user}}` and `{{login_password}}`, then answering "No" to "Stay signed in?", lands on the Start page at /Start.html.
- [READ] After sign-in the header shows the signed-in user's name.
- [READ] The user menu in the header lists My Profile, My Avatar, Change Password, My Phone Settings, My Tasks and Log Out.
- [READ] Choosing Log Out returns the user to the login page, and opening /Start.html afterwards shows the login page again.
- To confirm: a session that is idle or older than about an hour returns to the login page.

## 2. Start page (home dashboard)

- [READ] The Start page shows a breadcrumb beginning with "Home".
- [READ] The Start page shows these statistic tiles: Today's Avg Sale, MTD Sales Volume, Number of Sales Today, # Calls Made Today, Yesterday's Sales Volume, Today's Sales Volume, # Open Service Tickets, Number of Sales Yesterday, # Leads Received This Month, # Leads Received This Week.
- [READ] The Start page shows a "My Tasks" panel with a Past Due dropdown and a "See All Records" link.
- [READ] The Past Due dropdown offers: Past Due, Open + Recent, All Open, Due w/in 7 Days, Compl w/in 7 Dys.
- [READ] "See All Records" opens the To Do List page at /todo.html.
- [READ] The Start page shows a "Feeds" panel with two tabs, SYSTEM and ACTIVITIES. Choosing a tab shows that tab's list.
- [READ] The header shows a phone device selector and an Answer button.
- [READ] The header logo link returns to the Start page.
- [READ] The page shows a chat area with a "Type a message here..." box and a send button, and tabs named USERS, ALERTS and MORE.
- [READ] The footer shows a subscribe box with a SUBMIT button that stays disabled until an email is entered.
- [CHANGES DATA] Sending a chat message. To confirm: the message appears in the conversation.

## 3. Main navigation (side menu)

- [READ] A "Show side bar" control opens the side menu.
- [READ] The side menu lists these modules: Prospects, Sales, Call Center, Production, Marketing, Reports, Setup, Security, CanvassMaster, and a Home link.
- [READ] Choosing a module expands it and shows its pages.
- [READ] Choosing a page opens it and shows a breadcrumb of the form "Home > Module > Page".
- [READ] The Home link opens the Start page.
- [READ] Prospects lists: Search, Last, To Do List, Fast Entry, Cold Call Search, Lead Entry Form.
- [READ] Sales lists: Schedule, Assignment, Presentation, Tracking Log, Personal Calendar, Sale Differences, Assignment ANR, Assignment V2.
- [READ] Call Center lists: Detail, Overview, Issue, Forward Look, Inbound Leads, Dialing Results, Pipeline, Dial Control, Hours Worked, Callbacks, Appt Calendar, Appt Schedule, Cold Call Lists, Confirmation Summary, Cold Call Targets, Inbound Queue List.
- [READ] Production lists: Job Search, Milestone Grid, Last, Production Calendar, Service Calendar, Document Manager, Accounting (a sub-menu), Balances Due, Scheduling, S3 Browser, Images to Process, My Actions, Service Grid, Installer Acknowledgements.
- [READ] Marketing lists: ValCodes, Maps, Zipcode Mgmt, Time Schedule, Import DNC List, Event Hours, Source Overview, Source Specific, Offers, Lists, Creatives, Val Code Costs, Email Server, Direct Mail, Marketing Cost Categories, Marketing Cost Detail, My Time Schedule.
- [READ] Reports lists: Report Generator, Report Archive, Report Scheduler, Report Schedule Times, Result Graph, Dashboards (a sub-menu with Call Center, Production, Executive).
- [READ] Setup lists these sub-menus: Global, Customer, Territory, Job, Call Mgmt, Milestone, Query, Mail, Conversion, Next Actions, My Home Renovator.
- [READ] Security lists: User Access, Tables, Setup Table Detail, Users, Menus, SubMenus, Lvl3Menu, SQL Jobs, SQL Job Detail, Employees, Export, Import Setup, Passwords, Security Log, IP WhiteList, Hours Schedule, Hours of Operation, S3 Bucket Rights, Training, Notification History, Source API Access, Post Endpoints, SMS Registration.
- [READ] CanvassMaster lists: Map View, Canvass Points, Canvass Devices, Canvassers, Canvass Teams, Product Needs.

## 4. Prospects: customer search

Page: Prospects > Search (/FindCust.html)

- [READ] The page shows a Search panel and a Search Results panel.
- [READ] The Search panel offers Phone, Last Name, Prospect # and Job # boxes, a "Sounds Like" checkbox and a "Partial Match" checkbox.
- [READ] The Search panel offers a Clear link, a More button and a "Go >>" button.
- [READ] Choosing More reveals extra search fields: Address 1, Address 2, First Name, City, State, Zip/Postal Code, Email, Appt Date, Contract Date, Gross Sale $, and selectors for market, sales rep, source and promoter. To confirm: these fields exist on the page but were not seen opened.
- [READ] The results panel has paging controls (<<, <, >, >>), a "Go to page" selector, a "Row count" selector (4, 10, 25, 50, 100, 250, 500) and a "Sort By" selector (Last Name, First Name, Address, City, Prospect ID#, Job #) with Asc and Desc.
- [READ] The results table has these columns: Select, Prosp #, Last Name, First Name, Phone, Address, City, State, Zip, Job #, Contract Dt, Sale $.
- [READ] Entering a last name and choosing "Go >>" lists matching prospects in the results table. To confirm.
- [READ] Searching for a last name that matches nobody shows an empty result list or a no-results message. To confirm.
- [READ] Choosing Clear empties the search boxes.
- [READ] Changing "Row count" changes how many rows are listed, and the paging controls move between pages. To confirm.
- [READ] Selecting a row opens that prospect's Contact Detail page. To confirm.
- [READ] The Back link returns to the previous page. Known issue from an earlier automated run: Back left the page unchanged.
- [READ] The Start page offers the same search in a pop-up panel opened from the header search icon, with Phone, Last Name, Prospect # boxes, a "Search >>" button and a Clear link. The panel is closed when the Start page first loads.

## 5. Prospects: contact detail

Page: Prospects > Last (/LeadDetail.html?CustID=Last) opens the most recently viewed prospect.

- [READ] The page shows the heading "CONTACT DETAIL", the prospect's name and a Prospect ID.
- [READ] The page shows these tabs: General, Overview, Property, Calls, Callbacks, To Do, Nearby, Sales, Notes, Email, Documents.
- [READ] Choosing each tab shows that tab's content without leaving the page.
- [READ] The General tab shows a "PROSPECT INFO" block with a Name section, an Address section, a Phone section and Directions.
- [READ] The General tab shows a leads table with these columns: Entry Date, Product, Dispo, Curr Appt, Market, Rank, Script.
- [READ] The Phone section offers a phone lookup selector whose first option is "Dial Five9".
- [CHANGES DATA] Editing the prospect's name, address or phone and saving. To confirm: the saved values show after a reload.
- [CHANGES DATA] Adding a note on the Notes tab. To confirm: the note appears in the list.
- [CHANGES DATA] Adding a to-do item on the To Do tab. To confirm: it appears on the To Do List page.
- [CHANGES DATA] Sending an email from the Email tab. To confirm.

## 6. Prospects: to-do list

Page: Prospects > To Do List (/todo.html)

- [READ] The page shows the heading "To Do List".
- [READ] The page offers a View selector with: Mine Only, All, By Workgroup, By Employee.
- [READ] The page offers a Range selector whose options include Past Due, Due within 7 Days, All Open Items and two "Completed in" ranges.
- [READ] The page offers a Refresh button.
- [READ] The list has these columns: Edit, Type / Due, Assigned To, Notes, Type, Record, Entered, Completed.
- [READ] Changing View or Range and choosing Refresh reloads the list for that choice. To confirm.
- [CHANGES DATA] Choosing Edit on a row opens an edit form with category, assigned workgroup, assigned employee, due date, a completed checkbox and notes. Saving it updates the row. To confirm.

## 7. Prospects: lead entry form

Page: Prospects > Lead Entry Form (opens /LeadEntryFormMC.html)

- [READ] The page shows the heading "Lead Entry Form".
- [READ] The form offers: First Name, Last Name, CoOwner First, CoOwner Last, Phone Number, Alt Phone, Address, City, State, Zip, Email, Product, Promoter, Source, Sub Source, Appt Date, Appt Time, a homeowner consent checkbox, and Notes.
- [READ] The Product selector includes Bath, KitCF, KitRef and PatioDr.
- [READ] The Source selector includes BJs, Canvass, Home Show and Malls.
- [READ] The Appt Time selector offers half-hour slots starting at 7am.
- [READ] The form offers these buttons: Forward Look, Hide Promoter Src/Sub, Clear, Submit.
- [READ] Choosing Clear empties the form.
- [READ] Choosing "Hide Promoter Src/Sub" hides the Promoter, Source and Sub Source fields. To confirm.
- [READ] Choosing Forward Look shows appointment availability. To confirm.
- [CHANGES DATA] Submitting the form with the required fields filled creates a lead. To confirm: which fields are required, and what confirmation is shown.
- [READ] Submitting the form empty shows validation messages and creates nothing. To confirm.

## 8. Prospects: fast entry

Page: Prospects > Fast Entry (/FastEntry.html)

- [READ] The page shows two tabs: "PROSPECT & LEAD" and "PROSPECT, LEAD & APPOINTMENT".
- [READ] The form offers: Prefix, First Name, Last Name, Suffix, Address1, Address2, Zip, City, State, Phone, Phone Type, Email, Email 2, Directions, entry date, Product, Qty, Sales Rep, Promoter, Grade, Source, Source-Sub and notes.
- [READ] The Phone Type selector includes Home, Work, Cell and Pager.
- [READ] The Grade selector includes Priority, Prime, Plus and Cxl/Save.
- [READ] The page shows a "Potential Matches" panel and an "Errors and Warnings" panel.
- [READ] The page offers Clear and Submit.
- [CHANGES DATA] Submitting a complete form creates a prospect and a lead. To confirm.
- [READ] Entering details that match an existing prospect lists it under Potential Matches. To confirm.
- [READ] Submitting with required fields missing lists the problems under Errors and Warnings. To confirm.

## 9. Prospects: cold call search

Page: Prospects > Cold Call Search (/FindCC.html)

- [READ] The Search panel offers Phone, Last Name and ID # boxes, a Clear link and a "Search >>" button.
- [READ] The results table has these columns: CCD ID#, Last Name, First Name, Phone, Address, City, State, Zip, List.
- [READ] The results offer paging, a row count selector and a Sort By selector (Last Name, First Name, Address, City).
- [READ] Searching by last name lists matching cold-call records. To confirm.

## 10. Sales: schedule, assignment and presentation

- [READ] Sales > Schedule (/SalesSched.html) shows "Sales Schedule" with a Market selector, a date box, a Refresh button and an Edit button.
- [READ] The schedule grid shows seven day columns starting from the chosen date, a "Sales Rep Name" column, slot columns M, A, LA and E, and a Transfer column.
- [READ] Changing Market or the date and choosing Refresh reloads the grid. To confirm.
- [READ] Sales > Assignment (/Assignment.html) shows a Market selector, a date box, "Hide Off Sched" and "Hide Custom Notes" checkboxes and a Refresh button.
- [READ] The Assignment grid has these columns: Unassigned Appointments, Morning, Afternoon, Late Afternoon, Evening, Sales Rep.
- [READ] Sales > Assignment ANR adds summary figures: # of Appointments, Miles Driven, Expected Value, Efficiency.
- [READ] Sales > Assignment V2 shows "Sales Rep Availability" and "Appointments" sections with the same time-of-day columns plus Market.
- [READ] Sales > Presentation (/Present.html) shows a Market selector, a date box, a Sort By selector (Sales Rep, Appt Time, Dispo, Status), and Refresh, Email All, Edit and Email buttons.
- [READ] The Presentation table has these columns: Edit, Sales Rep, District, Customer, Disposition, Follow Up, Email, Status, and shows appointment and sales totals.
- [READ] Sales > Personal Calendar (/Calendar.html) shows a month calendar with day columns SUN to SAT and OPTIONS, TODAY, CALENDAR, WEEK and LIST buttons.
- [READ] Choosing WEEK or LIST changes the calendar view, and TODAY returns to the current date. To confirm.
- [READ] Sales > Tracking Log shows a "Sales Tracking Log" table with columns View, Sales Rep(s), Customer, City/State, Contract Date, Product, Status, Gross$, Deposit$, Funded Date, Good Business, a filter selector, a page selector and a row count selector.
- [CHANGES DATA] Assigning an appointment to a sales rep on an Assignment page. To confirm.
- [CHANGES DATA] Editing a presentation result with Edit. To confirm.
- [CHANGES DATA] Email and Email All on the Presentation page send email. To confirm.

## 11. Call Center

- [READ] Call Center > Detail (/Appointments.html) shows "Appointment Detail" with a Market selector, a date box and columns Morning, Afternoon, Late Afternoon, Evening.
- [READ] Call Center > Overview (/SchOverview.html) shows "Appointment Overview" with a Market selector, a date box, and columns Date, Time Slot, Requests, Confirmed, Verified, Set, Follow Up, Needed, Over.
- [READ] Call Center > Issue (/Issue.html) shows a Market selector, a date box, a Sort By selector, and Check All, Check CNF Only, Uncheck All and Save buttons.
- [READ] The Issue table has these columns: Market, Customer, City/St/Zip, Source-Sub, Phone, Appt Time, Source, Product, Dispo, Grade, Issue, and shows record totals.
- [READ] Call Center > Forward Look (/Forwardlook.html) shows a Market selector, a legend of Not Available, Available and Can Overbook, and a grid of time slots against the next 13 days.
- [READ] Changing the Market on Forward Look reloads the grid for that market. To confirm.
- [READ] Call Center > Inbound Leads (/Inbound.html) shows the number of leads in the queue, the number not checked out, and a "Get Next Inbound Lead to Process" button.
- [READ] Call Center > Dialing Results (/callcenter.html) shows an Agents selector, Start Date and End Date boxes, a Mode selector (By Result, By Agent, By Call Type, By Queue), a Refresh button, and a table with Group, # Calls and View columns and a Total row.
- [READ] Call Center > Pipeline (/pipeline.html) shows a Filter selector, a "Toggle View" button, and a table with Queue, # Leads, Available To Call and View columns and a Totals row.
- [READ] Call Center > Dial Control (/dialcontrol.html) shows a grid of queues with a "Show entries" selector and a Search box.
- [READ] Call Center > Cold Call Lists (/ccupload.html) shows "Previously Uploaded Cold Call Files" with columns Id, Descr, Loaded, Expires, File Name, Script, # Recs, # Avail, Default Source, Active, Action, and an UPLOAD FILE button.
- [READ] Call Center > Appt Calendar and Appt Schedule open calendar pages.
- [CHANGES DATA] "Get Next Inbound Lead to Process" checks a lead out to the user. To confirm.
- [CHANGES DATA] Save on the Issue page stores the checked rows. To confirm.
- [CHANGES DATA] UPLOAD FILE adds a cold call list. To confirm.
- [CHANGES DATA] Changing a cell on Dial Control changes dialing rules. To confirm.
- [CHANGES DATA] Answering, holding, transferring or hanging up a call from the header phone controls. Needs a live call. To confirm.

## 12. Production: jobs

- [READ] Production > Job Search (/JobFilters.html) shows a Search panel with Last Name, Phone, Job #, Prospect #, Address1, City and Svc Ticket# boxes, a "Sounds Like" checkbox, a Clear link, a More button and a "Search >>" button.
- [READ] The Job Search results table has these columns: Select, District, Market, Customer Name, Address1, City, State, Zip, Contract Date, Gross Sale $, Product, Sales Rep Name, Sales Rep Name 2, Job_id, Job Number, Status, Last Modified, Last Svc Entered.
- [READ] The results offer paging, a row count selector (10, 25, 50, 100, 250 and one more) and a Sort By selector with Asc and Desc.
- [READ] Searching by last name lists matching jobs, and selecting a row opens that job's Job Detail page. To confirm.
- [READ] Production > Last (/JobDetail.html?jobid=Last) shows "JOB DETAIL" with a "GENERAL INFORMATION" block showing Name, Phone, Email and Address.
- [READ] Job Detail shows these tabs: General, Milestone Dates, Service, Payments, To Do, Comments, Notes, Documents, Permits, Commissions, Job Cost, Change Orders, Financing, Email.
- [READ] The General tab shows Status and Date, and sections named Customer Info, Contract, Sales Rep / Commission, Financing, Resources, Additional Products, User Field, Job Sub Tables and Job Reports.
- [READ] Job Detail offers a "Generate Job#" button.
- [READ] Production > Milestone Grid (/MilestoneGrid.html) shows Filter, Search and Refresh buttons, a "Show entries" selector (100, 250, 500, All), and columns including Customer Information, Job Number, Market, Contract Date, Product/Vendor, Sales Rep(s), Installer(s), Job Status, Contract Amount, Financing, Measure, Ordered, Permit Applied, Ship and Receive.
- [READ] Production > Installer Acknowledgements (/joback.html) shows a Market selector, a date box, a Sort By selector (Resource, Appt Time), a Refresh button, and columns Resource, Market, Customer, Job Type, Appointment, Status.
- [READ] Production > Document Manager (/DocMgr.html) shows "Step 1. Select a document to process", an Instructions panel, Group, Un-Group and Delete buttons, and columns DocDate, FileName, From, Subject, Doc Type, Preview, Select, Group, Process.
- [READ] Production > Production Calendar, Service Calendar and Scheduling open calendar pages.
- [READ] Production > S3 Browser opens a file browser page. Its content was not captured during the walk.
- [CHANGES DATA] Changing a job's status, contract or financing values on Job Detail and saving. To confirm.
- [CHANGES DATA] "Generate Job#" assigns a job number. To confirm.
- [CHANGES DATA] Group, Un-Group, Delete and Process in Document Manager. To confirm.

## 13. Production: accounting

- [READ] Production > Accounting lists: AR Payments, AR Pending, AR Batches, Income Payments, Income Pending, Income Batches, Sales New, Sales Pending, Sales Batches, Commissions to Pay, Commissions Pending, Commission Batches, Installs New, Installs Pending, Install Batches, Operating Stmt, QB Sync.
- [READ] Each accounting page except QB Sync opens as a table page (see section 17).
- QB Sync was not opened during the walk, because loading it may start a sync. To confirm what it shows.

## 14. Marketing

- [READ] Marketing > Maps (/cmmap.html) shows a map with zoom in and zoom out buttons and a key reading "Last 100 Leads by Source".
- [READ] Marketing > Email Server (/MailSvr.html) shows three steps, a "Select A Filter" selector (including No Contact, Appt Reminder, New Installations), a "Get Count" button and a "Filter Results" box.
- [READ] Marketing > Direct Mail (/MailExport.html) shows a "Select A Filter" selector, a "Get Count" button and a "Filter Results" box.
- [READ] Choosing a filter and "Get Count" shows how many records match. To confirm.
- [READ] Marketing > Import DNC List (/LoadDNC.html) opens. Known issue seen during the walk: the page showed an alert reading "Error reading server directory" on load.
- [READ] Marketing > Zipcode Mgmt and Time Schedule open. Their content was not captured during the walk.
- [READ] The other Marketing pages (ValCodes, Event Hours, Source Overview, Source Specific, Offers, Lists, Creatives, Val Code Costs, Marketing Cost Categories, Marketing Cost Detail, My Time Schedule) open as table pages (see section 17).
- [CHANGES DATA] Sending a mailing from Email Server step 3. To confirm.
- [CHANGES DATA] Importing a Do Not Call list. To confirm.

## 15. Reports and dashboards

- [READ] Reports > Report Generator (/ReportCtrl.html) shows a Group selector (Call Center, General, Letters, Marketing, Production, Sales, Setup) and a Name selector.
- [READ] Choosing a Group fills the Name selector with that group's reports. To confirm.
- [READ] Choosing a report shows its parameters and a way to run it. To confirm.
- [READ] Reports > Dashboards > Executive (/dashboard.html?dbdid=3) shows a dashboard selector with: 1 Call Center Dashboard, 2 Production Dashboard, 3 Executive Dashboard, 4 Setter Goals, 5 Map, plus Gallery and Slideshow options.
- [READ] Choosing another dashboard in the selector loads that dashboard's charts. To confirm.
- [READ] Reports > Report Archive and Result Graph open. Their content was not captured during the walk.
- [READ] Reports > Report Scheduler and Report Schedule Times open as table pages (see section 17).

## 16. User profile

Page: user menu > My Profile (/userprofile.html)

- [READ] The page shows the user's name, EMAIL and MESSAGE buttons, and a Tasks summary with open, past due and completed counts.
- [READ] The page shows these tabs: PERSONAL INFO, AVATAR, CHANGE PASSWORD, QUERIES, CHARTS.
- [READ] PERSONAL INFO shows: User Name, First Name, Last Name, Address, City, State, Zip Code, Home Phone Number, Mobile Number, Email, and an opt-in checkbox for company messages, with Save Changes and Cancel buttons.
- [READ] CHANGE PASSWORD shows Old Password, New Password and Confirm Password boxes. To confirm.
- [CHANGES DATA] Saving changed personal details. To confirm.
- [CHANGES DATA] Changing the password. Do not run this with the shared test login.

## 17. Table pages (Setup, Security and other list editors)

About 205 menu entries open the same table page (/Edit.html?Tbl=<name>, or /EditTable.html for Scfs and Branch Zips).

- [READ] A table page shows the table's name as its heading and a breadcrumb for its menu path.
- [READ] A table page shows a grid with the table's columns, a filter box labelled "Click on a column", a "Go to page" selector and a "Row count" selector (10, 25, 50, 100 and more).
- [READ] Example: Setup > Territory > Markets shows columns Edit, ID, ShortName, MediumName, LongName, ManagerID, AdminID, Phone, Fax, Active, TimeSlot1, TimeSlot2.
- [READ] Example: Setup > Territory > Scfs shows columns ID and SCF.
- [READ] Changing "Row count" changes the number of rows shown, and "Go to page" moves between pages. To confirm.
- [CHANGES DATA] Choosing Edit on a row opens it for editing, and saving updates the row. To confirm.
- [CHANGES DATA] Adding or deleting a row. To confirm whether each table allows it.

Tables reachable from the menu:

- Setup > Global: Help Text, Reports Table, Report Params, Config, Fiscal Calendar, Time Periods, Tasks, Emp Job Types, HTML Colors, License/Registration, Import Specs, Import Fields, Screen Colors, User Fields, Document Types, Pop3 Accounts, Pop3 Log, Customizations, Batch Processes, Tab Titles, Rec Types, Export Column Descriptions, Web Schedule, Browsers, User Lookup Values, Chart Parameters, Map Queries, Note Category. Global also holds Office Settings and Chart Editor, which are separate pages not captured in the walk.
- Setup > Customer: Appt Times, Attribute Types, Attribute Values, Dispositions, LeadScreen, Name Prefix, Name Suffix, Rank, Source Codes, Source Groups, Source Subs, Start Times, Time Slots, Phone Search, Inbound Kill Reasons, Relationships, Phone Types, Inbound Phones, Convert Source, Edit Appt, Merge Prospects, Merge Employees, Merge SourceSubs.
- Setup > Territory: Markets, Product Groups, Locations, Location Types, Products, Regions, States, Sales Districts, Stores, Rep Colors, Scfs, Branch Zips, Lead Router, Org Units, Organization, Counties to Add, Product Organization, Product Org Units, Google Calendar, Sales Rep Goals, Emp Product Capabilities.
- Setup > Job: Hold Reasons, Installers, Job Status, Financing, Payment Types, Payment Methods, Job Filters, Filter Params, Paperwork Status, Vendors, Sale Types, Job Status Category, Service Status, Service Category, ToDo Items, Workgroups, Workgroup Members, Permit Types, Permit Status, Permit Authority, Commission Payment Types, Materials, Change Order Types, Finance Companies, Finance Plans, Schedule Item Types, Units of Measure, Job Cost Category, Job Sub Tables, Job Reports, Job Call Type.
- Setup > Call Mgmt: Result Codes, Call Types, Call Queues, Queue Detail, Call Tiers, Calls In Process, Call Filters, Call Users, DNC Params, DNC Values, DNC Area Codes, Mobile Overrides, Wireless PINs, Call Deferral Overrides, Script Defaults, Calling Scripts.
- Setup > Milestone: Milestone Plans, Date Types, Milestones, Milestone Calc Types, Milestone Defaults, Grid Colors.
- Setup > Query: Query, Query Detail, Query Parameters, Query Index.
- Setup > Mail: Message Text, Mail Categories, Email Status Codes, Mail Filters, Mail Batches, Attachment List, Attachment Types, Email Batch. Mail also holds WebMail, a separate page not captured in the walk.
- Setup > Conversion: Sources.
- Setup > Next Actions: Next Action Tracks.
- Setup > My Home Renovator: Finance Mapping, MHR Products, MHR SSClub Mapping.
- Security: Tables, Setup Table Detail, Users, Menus, SubMenus, Lvl3Menu, SQL Jobs, SQL Job Detail, Employees, Passwords, Security Log, IP WhiteList, Hours Schedule, Hours of Operation, S3 Bucket Rights, Notification History, Source API Access, Post Endpoints.
- CanvassMaster: Canvass Points, Canvass Devices, Canvassers, Canvass Teams, Product Needs.
- Sales: Tracking Log, Sale Differences.
- Call Center: Hours Worked, Callbacks, Confirmation Summary, Cold Call Targets, Inbound Queue List.
- Production: Balances Due, Images to Process, My Actions, Service Grid, and the accounting tables in section 13.

## 18. Security and administration pages

- [READ] Security > User Access (/Security.html) shows "User Security" with Users and Profiles views, a "Search for record" box, and columns ID, LastName, FirstName, UserName, Branch Access, Assign, Profile.
- [READ] Typing in "Search for record" narrows the user list. To confirm.
- [READ] Security > Export (/ExportCtrl.html) shows a wizard with steps START, SOURCE, COLUMNS, CRITERIA, SORT, FINISH, and data source choices VIEW, TABLE, REPORT, SQL STMT and SAVED SPEC.
- [READ] Security > Import Setup (/importsetup.html) shows a Spec selector, "Show/Hide InQ", Test and "Add New" buttons, and columns Edit, ID, Field Name, Field Type, Value.
- [READ] Security > Training (/training.html) shows "LeadPerfection Training" with sections including Leads and Appointments, Appointment Setter and Routine Maintenance, each with a "Watch Now" button.
- [READ] Security > SMS Registration (/SMSRegistrationForm.html) shows a form with sections Company Info, Company Address, Primary Contact, Secondary Contact (optional) and Anticipated Usage, required fields marked with *, and Clear and Submit buttons.
- [CHANGES DATA] Changing a user's branch access or profile. To confirm.
- [CHANGES DATA] Running an export to its FINISH step. To confirm what is produced.
- [CHANGES DATA] Submitting the SMS Registration form. Do not run this in a shared environment.
- The Passwords, SQL Jobs and Post Endpoints tables were not opened during the walk.

## 19. CanvassMaster

- [READ] CanvassMaster > Map View (/CMMap.html) shows a map with From and To date boxes, a key showing the number of points loaded, and zoom in and zoom out buttons.
- [READ] Changing the From and To dates reloads the points on the map. To confirm.

## 20. Behaviour across all pages

- [READ] Every page reached from the menu loads with HTTP status 200 for the automation test user and does not return to the login page.
- [READ] Every menu page except the login page shows the header (logo, phone selector, Answer button, user menu) and the side menu.
- [READ] Pages finish loading within a reasonable time. An earlier automated run measured several controls taking about 5 seconds to settle.
- [READ] No page shows a script error. Known issue from an earlier automated run: a page raised "ReferenceError: $chatUserID is not defined".
- [READ] Form controls have accessible names and text meets colour contrast rules. Known issues from an earlier automated run: unnamed selects and buttons, unlabelled form fields and low-contrast text on Start, To Do List and Search.

## Not covered by this document

- Pages opened but not captured: S3 Browser, Zipcode Mgmt, Time Schedule, Report Archive, Result Graph, Office Settings, WebMail.
- Pages not opened: QB Sync, Chart Editor.
- Only the Markets, Scfs and Sales Tracking Log tables were opened. The other table pages are assumed to follow the same layout.
- Every "to confirm" result, and every [CHANGES DATA] requirement, describes behaviour that was not exercised.
- Only one user was used. What other roles can see or do is unknown.
- Live phone calls, uploaded files, sent emails and text messages were not tried.
