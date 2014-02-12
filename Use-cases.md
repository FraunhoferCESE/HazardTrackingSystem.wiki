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
    - Title.
    - Cause description
3. The system populates the form with following data:
    - Cause number = in ascending order starting with 1.
4. The user enters the cause title.
5. The user enters/edits the rest of the fields.
6. The user saves the cause to the database.
7. The system confirms the cause was saved.

###Exceptions: 
* 4. The user doesn't enter the title
    - 4.a The system informs the user that the title is required.
    - 4.b The system allows the user to continue editing.
* 6. The cause cannot be saved unless the title is specified.
    - 6.a The system displays a notification that the title is required.
    - 6.b The system does not save any changes.
    - 6.c The system retains all previously entered data until the user navigates from the page or successfully saves the data
* 7. The system cannot save the cause.
    - 5.a The system informs the user what is preventing the cause from being saved.
    - 5.b The user should be presented with a cause form containing all of the information they previously entered.

###Alternates:
* 4 The user elects to link to a cause in another hazard report
    - 4.a The user selects the cause from another hazard report for this project.
    - 4.b The system automatically populates the cause fields with the content from the linked hazard report
    - 4.c The user can select an option to edit the linked cause.
    - 4.d. The system displays a warning that any edits to the cause will be reflected in other hazard reports.
    - 4.e. Return to step 6
* 5.a The user may elect to not provide the description.
* 7.a If the control is missing any fields required (title), this fields are listed along with a warning message.

###Questions:
* Should adding a new cause be possible within the form that creates the HR?
    - The user should be able to add a new hazards, cause, controls, and verifications all in one step.
* If not on the form itself where should adding a cause be done?
    - For now, let's present everything together. We may add a "Cause view" later that shows just a list of causes.
* When user has finished his HR and input a few causes but then needs to add more causes, how should that be handled (a small form just to input causes or should the whole HR open up)?
    - I think probably on the HR form. I think we need maybe a page with multiple tabs. We can do multiple pages as a last resort, but that won't be very elegant.
* Is there any other info needed here?
    - I don't think so.

##UC-03 New Control added to a HR.
**Name:** Create a new control.  
**Actor:** A user.  
**Precondition:** User has created a HR.  
**Trigger:** None.  
**Post-condition:** The new control is saved to the system.     

###Success scenario
1. User selects the option to create a new control.
2. The system presents the user with a blank control form consisting of the following fields:
    - Control #.
    - Title.
    - Control group.
    - Description.
    - Field to associate a control with a verification.
3. The system populats the form with the following data:
    - Control # = in ascending order starting with 1.
4. The user enters the title.
5. The user enters/edits the rest of the fields.
6. The user saves the control to the database.
7. The system confirms the control was saved.

###Exceptions:
* 4. The user doesn't enter the title.
    - 4.a The system informs the user that the title is required.
    - 4.b The system allows the user to continue editing.
* 7. The system cannot save the control.
    - 6.a The system displays the error which is preventing the control from being saved.
    - 6.b The user should be presented with the control form he was previously working on.

###Alternats:
* 4 The user elects to link to a control in another hazard report
    - 4.a The user selects the control from another hazard report for this project.
    - 4.b The system automatically populates the control fields with the content from the linked hazard report
    - 4.c The user can select an option to edit the linked control.
    - 4.d. The system displays a warning that any edits to the controlwill be reflected in other hazard reports.
    - 4.e. Return to step 6
* 5.a The user may elect to not provide the description.
* 7.a If the control is missing any fields required (title), this fields are listed along with a warning message.

###Questions:
* How is the control number constructed? Should it be two numbers where the first refers the cause it's being added to? f.ex. 1.1 where the first number refers to the cause and the second is the number of control? If so how should it be handled if user wants to associate the control with more than one cause?
    - Yes, 1.1 where the first number is the cause and the second is the control.
    - If a control is linked to more than one cause, use the number of the lowest-numbered cause.
* What if there are no causes, can you add a control then?
    - Yes.
* Can you add more control groups?
    - Yes, this field should have a list of existing options, but people should also be able to enter a new value.
* Where does the user input a control? In the same form as before? Maybe in a different tab of the form?
    - Yes, maybe in a different tab.
* Should there be a default group for a control if the user doesn't define it?
    - No.
* Are you able to create a control without the description? (f.ex. define the group and to which verification to belongs and then come back to it)
    - There probably needs to be SOMETHING, whether a description or title.

##UC-04 New Verification is added to a HR.
**Name:** Create a new verification.  
**Actor:** A user.  
**Precondition:** User has created a HR.  
**Trigger:** None.  
**Post-condition:** The new verification is saved to the system.     

###Success scenario
1. User selects the option to create a new verification.
2. The system presents the user with a blank verification form consisting of the following fields:
    - Verification #.
    - Title.
    - Which control the verification applies to.
    - Description of verification.
    - Verification type.
    - Responsible party for the verification.
    - Field to associate verification with a control.
    - Estimated completion date.
    - The verification  status.
3. The system populates the form with the following data:
    - Verification # = in ascending order starting with 1.
    - Verification status = open.
4. The user enters the title.
5. The user enters/edits the rest of the fields.
6. The user saves the verification to the database.
7. The system confirms the verification was saved to the database.

###Exceptions:
* 4. The user doesn't enter the title.
    - 4.a The system informs the user that the title is required.
    - 4.b The system allows the user to continue editing.
* 7. The system cannot save the verification.
    - 6.a The system displays the error which is preventing the verification from being saved.
    - 6.b The user should be presented with the control form he was previously working on.

###Alternates:
* 5.a User may elect to not provide any information for the optional fields.
* 7.a If the control is missing any fields required (title), this fields are listed along with a warning message.

###Questions:
* Is verification always linked to a control?
    - The user should be able to create a verification without linking it.
* If verification is added but not linked to a control, is it possible to link it afterwards?
    - Yes.
* If it closed is it possible to open it again?
    - Yes.

##Questions related to how data is saved.
* What if user inputs invalid data? f.ex types something into the date fields?
    - The system should show a warning once the field loses focus. If the user attempts to save with Invalid data, the system should display errors and NOT save the information to the database, but keep all of the data in the form on the screen.
* What if user starts working on a HR/Cause/Control but then exsits the window, should data be saved?
    - Not to the main database tables, but we should have a "draft" storage of some sort that stays updated while the user is editing and can be used to retrieve incomplete forms in cases like this.
* Should data be saved on the fly or should there be a button that allows the user to either save the data or cancel?
    - Committing to the database should be an explicit Save button.
* User see he misspelled something after saving the HR, how does he edit it?
    - The save button should follow the Microsoft Word model -- the information is committed, but everything stays on the screen, along with a notification that the save was successful (or not). 