Uni is the internal facing website of Unitrans. All of the projects listed are my contributions during the time I have worked there.

# The Uni Home Page
<a href="http://imgur.com/Q33oeKd"><img src="http://i.imgur.com/Q33oeKd.png" title="source: imgur.com" /></a>

# Strikes 

### Strike Periods
<a href="http://imgur.com/PJwLk0O"><img src="http://i.imgur.com/PJwLk0O.png" title="source: imgur.com" /></a>

HR defines Strike Periods here. Strike Periods must never overlap and never have gaps in between each other. I implement these time constraints by using an abstract model linked list that applies to any structure that has a start and end date and these time constraints. To make a new Strike Period, HR can either copy the old one and update old fields or select "Create New Strike Period" from the drop down. Strike Periods in the future can be edited or deleted. If one is deleted the end dates and start dates of its neighbor strike periods will auto resolve.

<hr>

### Strike Types
<a href="http://imgur.com/HrDZJEO"><img src="http://i.imgur.com/HrDZJEO.png" title="source: imgur.com" /></a>

HR creates new Strike Types and assign values for a given Strike Period here. Strike Types exist independently of a Strike Period. This winlet allows HR to associate a Strike Type, Value, and Strike Period. 
<hr>

### Strike Issuing
<a href="http://imgur.com/KRubIul"><img src="http://i.imgur.com/KRubIul.png" title="source: imgur.com" /></a>

Route Supervisors enter Strikes here. The strikes that show up are only strikes that the RS viewing the page has issued. Issuing a strike is a 2-step process where the issuer must enter the occurrence time for the strike and then the remaining information. This is because strikes can be entered at any time in the past, so to determine the strike types that were available during the strike period in which the strike occurred, the datetime must first be known. Once entered, the strike will appear in Strike Review for HR to approve or deny the strike. The comment section is between HR and the issuing Route Supervisor.
<hr>

### Strike Review
<a href="http://imgur.com/8ajqCXC"><img src="http://i.imgur.com/8ajqCXC.png" title="source: imgur.com" /></a>

HR reviews issued strikes here. By checking multiple boxes they can mass approve or deny a set of strikes. The comment section is between HR and the issuing Route Supervisor
<hr>

### Employee Strikes
<a href="http://imgur.com/SJ90bwX"><img src="http://i.imgur.com/SJ90bwX.png" title="source: imgur.com" /></a>

Employees view their strikes here. The table on top presents the current Strike Period information. The red bar above the bottom table notifies the employee that they are on probation from 9/9 to 3/24. In the bottom table the employee has contested all of his strikes; they are pending for approval or denial as signified under the status column. The Value column is the Strike's value on issuance while the Effective column is how many points are counted towards a probation. If an Employee gets a Negative Strike (these are good!) then it can subtract its value from the strikes that come after the Negative Strike. Note I will be using "Positive Strike" to denote the bad kind of Strike. Negative Strikes have a window of activity where a Positive Strike can occur and still use that Negative Strike. There is also the case where not all of the Negative Strike's value is used up on 1 Positive Strike which results in the Negative Strike being claimed by multiple Positive Strikes. If any Positive Strike is contested and approved then all Negative Strikes that are claimed by the Positive Strike must be unassigned and an attempt to assign them must be made. After this, the employee's strikes are evaluated to determine if a probation should be created or extended. The cases I have presented are not comprehensive but present a typical flow in the process of evaluating strike probation.

<hr>

### Strike Contests
<a href="http://imgur.com/vh5VgvA"><img src="http://i.imgur.com/vh5VgvA.png" title="source: imgur.com" /></a>

HR approves or denies strike contests here. Denial of a strike contest causes a simple state change to the strike. Approval of a strike contest, triggers an evaluation of probation and a possible reassignment of any associated Negative Strikes. The comment section is between HR and the employee that the strike was issued to.

<hr>

### Strike Lookup
<a href="http://imgur.com/xf6CvFs"><img src="http://i.imgur.com/xf6CvFs.png" title="source: imgur.com" /></a>
<a href="http://imgur.com/as2QSd6"><img src="http://i.imgur.com/as2QSd6.png" title="source: imgur.com" /></a>

HR queries for employee strikes and strike probations here. When an employee gets a strike probation, he or she meets with the HR to discuss potential problems and repercussions. The HR can use this winlet to lookup the related strikes of the strike probation. In addition, the HR can review the general trend of issued strikes by filtering on Strike Type. 

<hr>


# Scheduling

### Scheduling Period
<a href="http://imgur.com/qMc4kAj"><img src="http://i.imgur.com/qMc4kAj.png" title="source: imgur.com" /></a>

HR creates Scheduling Periods here. A Scheduling Period encompasses a set of shifts and defines a period when they take place. It also defines when priority for the Scheduling Period occurs--priority is a time period where employees sign up for shifts during their given time slots.

<hr>

### Scheduling Time
<a href="http://imgur.com/KflOgWx"><img src="http://i.imgur.com/KflOgWx.png" title="source: imgur.com" /></a>

HR assigns employee time slots for shift sign ups here. Based on their role and their lifetime hours, they will get a different level of priority for shift sign ups. This process used to be manually calculating the priority of each employee; I created a role priority system and used the new Lifetime Hours calculation to generate an excel file which sorted employees on these criteria. The HR can still edit and save individual time slots in the bottom table. <hr>

### Priority List File
<a href="http://imgur.com/Ond0YtL"><img src="http://i.imgur.com/Ond0YtL.png" title="source: imgur.com" /></a>

HR fills out this file and uploads it to the website where it is parsed and entered into the database. The employees are sorted by their role priority first and then sorted by their Lifetime Hours.

<hr>

### Role Priority
<a href="http://imgur.com/9HtBMQ3"><img src="http://i.imgur.com/9HtBMQ3.png" title="source: imgur.com" /></a>

HR assigns a priority level to certain roles here.

<hr>


# Lifetime Hours

<a href="http://imgur.com/wXWCW9c"><img src="http://i.imgur.com/wXWCW9c.png" title="source: imgur.com" /></a>

This is the new Lifetime Hours winlet, but the real work is in the backend. Lifetime Hours is the total hours an employee has worked in a time range--generally we are interested in their total hours over their lifetime with the company, hence the name. The previous implementation used a database table that had to constantly update based on who actually worked a shift once it ended. The update happens using a cronjob, but was consistently giving the wrong hours which resulted in many payroll issues. This was overly complex and had many dependencies throughout the site. I changed this by removing the static database table and implementing a dynamically calculated value. The calculation takes the start and end time difference of a shift and/or time card entry and aggregates the sum of the time. This happens for each job type that an employee has. The new Lifetime Hours calculation successfully corrected previous payroll errors and cemented a reliable system in place.

<hr>


# Job Types

<a href="http://imgur.com/OrW8TL8"><img src="http://i.imgur.com/OrW8TL8.png" title="source: imgur.com" /></a>

Payroll manager updates job types here. In the Job Type table there is a pay rate field and various other information. In the previous system when the pay rate changes, past payroll reports become erroneous when run using changed pay rates. To fix this, I created history tracking system of active time ranges for a job type to represent the various historical states of a job type. To deprecate a job type from usage, set the end date using the "Edit Dates" button. To create a new version click "Update Version" and the end date will automatically be set for the old version based on the new versions start date. The one constant identifier for a job type is the pay code. This is how I keep the various job types versions related.

<hr>


# Shift Coverage

<a href="http://imgur.com/pAk1Lqp"><img src="http://i.imgur.com/pAk1Lqp.png" title="source: imgur.com" /></a>
<a href="http://imgur.com/QQH487g"><img src="http://i.imgur.com/QQH487g.png" title="source: imgur.com" /></a>

Shift Coverage displays uncovered shifts, which are not covered by anyone, and coverable shifts, which are covered but posted here in hopes that another employee will take the shift. The manually assign feature allows those with the permission to make an employee cover a shift.

<hr>


# Employee Management

<a href="http://imgur.com/X4t19ot"><img src="http://i.imgur.com/X4t19ot.png" title="source: imgur.com" /></a>

A manager viewing this page sees the employees that they oversee. To do this, I implemented a simple recursive depth first search of our role structure tree.

<hr>


# Inactive Employees

<a href="http://imgur.com/hiPR0el"><img src="http://i.imgur.com/hiPR0el.png" title="source: imgur.com" /></a>

Payroll determines inactive employees who have yet to be inactivated on the website here. It searches for employees that have no Lifetime Hours from now to the number of months entered in the past.

<hr>


# Incidents

<a href="http://imgur.com/DyDBKAY"><img src="http://i.imgur.com/DyDBKAY.png" title="source: imgur.com" /></a>

This page is for logging incidents that occur during working hours.

<hr>


# Shift Posting

<a href="http://imgur.com/fBEokij"><img src="http://i.imgur.com/fBEokij.png" title="source: imgur.com" /></a>

I added a history tracking system for when shifts were posted for coverage. Shifts have two states in this regard: posted shifts show up in shift coverage where as non-posted shifts do not.

<hr>


# Type Management

<a href="http://imgur.com/Na30u98"><img src="http://i.imgur.com/Na30u98.png" title="source: imgur.com" /></a>

Throughout the site there are many types that have a name, alias, and is_active field. In order to merge the redundant pages that allowed interacting with these types, I created a type management page that takes advantage of this general form to dynamically create a type based on the model name entered. This is similar to what the Django Admin page does but localizes all of the type creation under one area. This particular page is only seen by the IT Department.

<hr>