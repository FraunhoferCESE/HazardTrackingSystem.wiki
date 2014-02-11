##Description of creating a HR
User opens up the system. Issues a command to create a new hazard report.
Finds the hazard number and writes it in, looks up the date and inputs it as the initial date.
Enters the Mission/Payload project name. Writes his name in as the person creating the HR report.
Enters in which review phase the report is in. Inserts the date HR is completed or revised.
If he feels needed idenifies the system/subsystem required for a complete understanding of the system.
Inputs the hazard group(fire,explosion, impact, etc). Inserts applicable safety requirements.
Types the title of the hazard and notes how severe it is. Then descripes the hazard. When this is done user should've succefully
created a hazard report.

##New hazard report.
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

Post-condition: User has successfully created a new hazard report.

Alternative paths:

* User starts working on a HR but the exsits the window before he finishes. Should the data be stored?
* Should the data be saved on the fly? Or have the user press a button to either save or cancel?
* What should happen if user inputs invalid data into a field? f.ex. types asdf into the date field?
* Is the user required to complete all the fields before he is able to save the HR?

Questions:

* What happens if hazard number is incorrect?
* What if user enters a hazard number  that already exists?
* What if user enters a date previous than the current date is? f.ex. 2/8/2014 but the current date is 
2/10/2014
* What if there are multiple people creating the HR? Is the user able to add more people?
* What is Applicable safety requiremenets? Is that something that has to be kept unique?
* Is it possible to add new hazard groups/category?
* How is the hazard number constructed? (The year in 2 digits format - two numbers - payload arconym) where the two numbers are 01 for the first HR and then 02 for the second one?