#Beta Testing Instructions

##Beta testing URL
* http://hts.fc-md.umd.edu:8080/jira

##Getting Started

The JIRA Hazard Tracking System (HTS) integrates with JIRA's built-in issue management. To create hazard using the HTS, you must first have a JIRA Project and parent Issue.

2. Create a new Issue for a project where Issue Type = Task. For example, Create a new Task named "Hazard Analysis". [[images/create_issue.png]]
3. Open the new Task. Select More->Create Subtask [[images/create_subtask.png]]
4. Choose Task Type = Hazard. Some new fields pertaining to hazards will appear (Hazard Title and Hazard Number). These fields are optional.[[images/subtask_hazard.png]]
5. After creating the subtask, you will see a URL that will take you to your hazard in the HTS, where you can begin editing all the hazard information. [[images/hazard_subtask_details.png]]

#Working with the HTS

* You may access the HTS at any time by clicking the HTS link in the JIRA menu at the top of the page [[images/jira_menu.png]]
* To create a new hazard, you must always create a new Hazard subtask in the JIRA issue tracker
* Permissions to view Hazards in the HTS are based on your permission to View and Edit issues in the parent JIRA project.

# Reporting issues
* Please distinguish between: Bugs, Must-Have enhancements, Really-Nice enhancements, and Everything Else
* You can compile Bugs, enhancement requests, and other issues manually and email them to llayman@fc-md.umd.edu can be created directly on GitHub here: https://github.com/FraunhoferCESE/hts-issues/issues/new (requires a GitHub account)
* You can find a list of current features to be considered here: https://github.com/FraunhoferCESE/hts-issues/issues/new. 
    * Select the `Labels` dropdown and then select `Features`. Features are high level. You can see small enhancements by selects `Labels -> Enchancements`. 
    * Selecting `Milestones -> M8 will show you items that are guaranteed to be implemented for delivery.
