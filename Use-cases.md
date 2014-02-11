## UC-01 Create a new hazard report
**Name:** Create a new hazard report  
**Actor:** a user  
**Precondition:** A project associated with a mission is set up in JIRA  
**Trigger:** None  
**Post-condition:** The new hazard report is saved to the system.

### Success scenario
1. The user selects the option to create a new hazard report
2. The system presents the user with a blank hazard report form consisting of the [[following fields|HazardReportForm]]:
    - Hazard report #
    - HAzard report title
    - Initial Preparation Date
    - Mission/Payload project name
    - Author name
    - Review Phase
    - HR completion date
    - HR revision date
    - System/subsystem
    - Hazard group
    - Applicable safety requirements
    - Severity and likelihood
    - Hazard description
3. The system populates the form with the following data:
    - Initial date = current system date
    - Mission/Payload project name = current JIRA project name
    - Author name = user's name
    - HR revision date = current system date
4. The user enters the hazard report number and title
5. The system verifies that the hazard report number does not exist
6. The user enters/edits any of the other data fields
7. The user saves the hazard report to the database
8. The system confirms the hazard report was saved and displays the hazard report title and number.


### Exceptions
* 4. The user does not enter the hazard report number or title.  
    - 4.a the system indicated that hazard title and number are required fields.  
    - 4.b the system allows the user to continue editing
* 7. The hazard report cannot be saved unless the hazard number and title are specified and the hazard report number is unique
    - 7.a the system displays a notification that these are required fields or that the hazard report number is taken
    - 7.b the system does not save any changes.
    - 7.c the system retains all previously entered data until the user navigates from the page or successfully saves the data
* 9. The system cannot save the hazard report
    - 9.a The system displays the error which is preventing the hazard report from being saved.
    - 9.b The user should be presented with a hazard form containing all of the information they previously entered.

### Alternates
* 5.a If the user enters a hazard report number that already exists, a warning is shown
* 6.a The user may elect to not provide any information for the optional fields.
* 8.a If the hazard report is missing any fields required for closing the hazard report (e.g., severity and likelihood), this fields are listed along with a warning message.



###Questions:
* What happens if hazard number is incorrect?
    - I don't think we should specify a format, but we can provide a recommendation.
* What if user enters a date previous than the current date is? f.ex 2/8/2014 but the current date is 2/10/2014
    - This is okay. Hazard reports may have been prepared offline before being entered into the system.
* What if there are multiple people creating the HR? Is the user able to add more people?
    - Good question. For now, let us assume that only one person is the responsible author, but this field can be changed.
* What is Applicable safety requirements? Is that something that has to be kept unique?
    - Not sure. We will have to get more details on this. This will be a later feature.
* Is it possible to add new hazard groups/category?
    - We should ask the customer this.
* How is the hazard number constructed? (The year in 2 digits format - two numbers - payload arconym) where the two numbers are 01 for the first HR and then 02 for the second one?
    - This is the recommended format, yes, but we will allow it to be flexible.

##UC-02 New Cause added to a HR.
**Name:** Create a new cause.  
**Actor:** A user.  
**Precondition:** User has created a hazard report.  
**Trigger:** None.  
**Post-condition:** The new cause is added to the database.

###Success scenario
1. User selects the option to create a new cause.
2. The system presents the user with a blank cause form consisting of the following fields:
    - Cause number.
    - Cause description
3. The system populates the form with following data:
    - Cause number = in ascending order starting with 1.
4. The user enters the cause description.
5. The user saves the cause to the database.
6. The system confirms the cause was saved.

###Exceptions: 
* 4. The user doesn't enter the description
    - 4.a The system informs the user that there is nothing to be saved. 
* 5. The system cannot save the hazard report
    - 5.a The system informs the user what is preventing the cause from being saved.

###Questions:
* Should adding a new cause be possible within the form that creates the HR?
* If not on the form itself where should adding a cause be done?
* When user has finished his HR and input a few causes but then needs to add more causes, how should that be handled (a small form just to input causes or should the whole HR open up)?
* Is there any other info needed here?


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