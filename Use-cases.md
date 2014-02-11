##New hazard report.
User opens up the system. Issues a command to create a new hazard report.
Finds the hazard number and writes it in, looks up the date and inputs it as the initial date.
Enters the Mission/Payload project name. Writes his name in as the person creating the HR report.
Enters in which review phase the report is in. Inserts the date HR is completed or revised.
If he feels needed idenifies the system/subsystem required for a complete understanding of the system.
Inputs the hazard group(fire,explosion, impact, etc). Inserts applicable safety requirements.
Types the title of the hazard and notes how severe it is. Then descripes the hazard. When this is done user should've succefully
created a hazard report.

1. User creates a new hazard report.
2. Enters the hazard report number.
3. Enters the iniation date.
4. Enters Mission/Payload project name.
5. Enters the name of person responsible for creating the HR.
6. Enter review phase.
7. Enters the revision date.
8. Identify the system/subsystem. (Optional)
9. Hazard group. 
10. Applicable safety requiremenets.
11. Hazard Title.
12. Hazard category.
13. Enters hazard probability.
14. Description of hazard.

**Post-condition: User has succefully created a new hazard report.**

###Questions:
* What happens if hazard number is incorrect?
* What if user enters a hazard number  that already exists?
* What if user enters a date previous than the current date is? f.ex 2/8/2014 but the current date is 2/10/2014
* What if there are multiple people creating the HR? Is the user able to add more people?
* What is Applicable safety requiremenets? Is that something that has to be kept unique?
* Is it possible to add new hazard groups/category?
* How is the hazard number constructed? (The year in 2 digits format - two numbers - payload arconym) where the two numbers are 01 for the first HR and then 02 for the second one?

##New Cause added to a HR.

User has gone through the proccess of creating a HR, then he adds a cause to the HR. Inputs the cause number and then a description of the cause.

**Pre-condition: User has created a HR.**

1. User adds a new cause to a HR.
2. Enter the cause number (starts with 1 and then goes on in ascending order).
3. Enters the cause description.

**Post-condition: A new cause has been added to the HR.**

###Questions:
* Should adding a new cause be possible within the form that creates the HR?
* If not on the form itself where should adding a cause be done?
* When user has finished his HR and input a few causes but then needs to add more causes, how should that be handled (a small form just to input causes or should the whole HR open up)? 

##New Control added to a HR.

User has created a cause and adds a new control to it. Inputs the control number. Defines in what control group it is and then writes a description explaining the control.

**Pre-condition: User has created a HR.**

1. User adds a new control to a cause.
2. Enters the hazard control number (starts with 1 and then goes on in ascending order).  
3. Enters the control group.
4. Enter the description.

**Post-condition: A new control has been added.**

###Questions:  
* How is the control number constructed? Should it be two numbers where the first refers the cause it's being added to? f.ex. 1.1 where the first number refers to the cause and the second is the number of control? If so how should it be handled if user wants to associate the control with more than one cause?
* What if there are no causes, can you add a control then?
* Can you add more control groups?
* Where does the user input a control? In the same form as before? Maybe in a different tab of the form?

##New Verification is added.

User has created a control and adds a new verification to it. 

**Pre-condition: User has created a HR.**

1. User adds a new verification to a control.
2. Enters the verification number (starts with 1 and then goes on in ascending order).
3. User specifies to which control the verification applies to. 
4. Input the verification status. 

**Post-condition: A new verification has been added.**

###Questions:
* Is verification always linked to a control?
* If verification is added but not linked to a control, is it possible to link it afterwards?
* If it closed is it possible to open it again?

##Alternative paths - applies to all of it:
* What if user inputs invalid data? f.ex types something into the date fields?
* What if user starts working on a HR/Cause/Control but then exsits the window, should data be saved?
* Should data be saved on the fly or should there be a button that allows the user to either save the data or cancel?
* User see he misspelled something after saving the HR, how does he edit it?