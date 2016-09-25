### Strikes:

I designed and implemented the Unitrans Strike System in conjunction with my manager and human resources. This system, at its core, is used for tracking employees’ misconducts and good deeds. If they reach a certain threshold of misconducts then they are put on probation. However, a probation must be dynamic since strikes can be contested and then nullified. Strikes can also be entered in the past which affects when the probation is created and if there should be an extension to the probation. 

### Scheduling:

I automated the Unitrans Priority Scheduling process. This is where the HR manager assigns time slots for employees to sign up for shifts. Based on their role and their lifetime hours, they will get a different level of priority for shift sign ups. This process used to be manually calculating the priority of each employee; I created a role priority system and used the new Lifetime Hours calculation to generate an excel file which sorted employees on these criteria. The HR manager fills out this file and uploads it to the website where it is parsed and entered into the database. This process transformed from a multiple work day endeavour to about an hour of work.


### Life Time Hours:

I designed and implemented a new way of calculating Lifetime Hours for employees. The previous implementation used a database table that had to constantly be updated based on who actually worked a shift. This was updated using a cronjob, but was consistently giving the wrong hours which resulted in many payroll issues. This was overly complex and had many dependencies throughout the site. I changed this by removing the static database table and implementing a dynamically calculated value. The calculation takes the start and end time difference of a shift or time card entry and aggregates the sum of the time. This happens for each job type that an employee has. The new Lifetime Hours calculation successfully stopped all of the payroll issues and allowed us to fix the mistakes that were previously made.  

### Job Types:

### Shift Coverage:

### Employee Management:

### Inactive Employees:

### Incidents:

### Shift Posting:

### Type Management:


