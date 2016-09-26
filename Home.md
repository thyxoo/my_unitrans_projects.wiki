# Strikes

I designed and implemented the Unitrans Strike System in conjunction with my manager and human resources. This system, at its core, is used for tracking employees’ misconducts and good deeds.

### Strike Issuing
<a href="http://imgur.com/KRubIul"><img src="http://i.imgur.com/KRubIul.png" title="source: imgur.com" /></a>

Route Supervisors can enter Strikes here. The strikes that show up are only strikes that the RS viewing the page has issued. Issuing a strike is a 2-step process where the issuer must enter the occurrence time for the strike and then the remaining information. This is because strikes can be entered at any time in the past, so to determine the strike types that were available during the strike period in which the strike occurred, the datetime must first be known. Once entered, the strike will appear in Strike Review for HR to approve or deny the strike. The comment section is between HR and the Route Supervisor.

<a href="http://imgur.com/8ajqCXC"><img src="http://i.imgur.com/8ajqCXC.png" title="source: imgur.com" /></a>

HR can review issued strikes here.   

# Scheduling

I automated the Unitrans Priority Scheduling process. This is where the HR manager assigns time slots for employees to sign up for shifts. Based on their role and their lifetime hours, they will get a different level of priority for shift sign ups. This process used to be manually calculating the priority of each employee; I created a role priority system and used the new Lifetime Hours calculation to generate an excel file which sorted employees on these criteria. The HR manager fills out this file and uploads it to the website where it is parsed and entered into the database.


# Life Time Hours

I designed and implemented a new way of calculating Lifetime Hours for employees. The previous implementation used a database table that had to constantly be updated based on who actually worked a shift once it ended. This was updated using a cronjob, but was consistently giving the wrong hours which resulted in many payroll issues. This was overly complex and had many dependencies throughout the site. I changed this by removing the static database table and implementing a dynamically calculated value. The calculation takes the start and end time difference of a shift and/or time card entry and aggregates the sum of the time. This happens for each job type that an employee has. The new Lifetime Hours calculation successfully corrected previous payroll errors and cemented a reliable system in place.

# Job Types

I implemented a history tracking system for job types. In the Job Type table there is a pay rate field and various other information. In the previous system, when the pay rate changes this makes past payroll reports erroneous. To fix this, I created a system of active time ranges for a job type to represent the various states during past and future time periods.

# Shift Coverage

Shift Coverage displays uncovered shifts, which are not covered by anyone, and coverable shifts, which are covered but posted here in hopes that another employee will take the shift.

# Employee Management

A manager viewing this page sees the employees that they oversee. To do this, I implemented a simple recursive depth first search of our role structure tree.

# Inactive Employees

To help payroll determine inactive employees who have yet to be inactivated on the website, I created a page that accepts a number of months to search for employees that have no life time hours from now to number_of_months in the past.

# Incidents

I created this page for logging incidents that occur during working hours.

# Shift Posting

I added a history tracking system for when shifts were posted for coverage. Shifts have two states in this regard: posted shifts show up in shift coverage where as non-posted shifts do not.

# Type Management

Throughout the site there are many types that have a name, alias, and is_active field. In order to merge the redundant pages that allowed interacting with these types, I created a type management page that takes advantage of this general form to dynamically create a type based on the type name entered. This is similar to what the Django Admin page does but localizes all of the type creation under one area.
