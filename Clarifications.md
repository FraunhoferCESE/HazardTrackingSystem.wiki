# September
* Regarding document generation. Right now, Mission Phases is an attribute of the Hazard, but not individual Causes. We need to verify with Chad and company if they want mission phases for Causes.

# For August demo
* The "UI flow" of Transfers, for both Causes and Controls
* Is the "default text" OK? 
* Who should the "Owner" of transferred causes be -- should it be set in the originating hazard report, or should it pull from the destination cause?
* Should Review Phase, Risk Category, Risk Likelihood have default values?
* Review of hazard report document generation

# For 6/10 demo
* Scenario: Hazard A, Cause 1 is transferred to "all causes" in Hazard B. What should happen in the following scenarios w.r.t. notification of Hazard A author, hazard closing, etc.
    * A cause is added to Hazard B?
    * A cause is removed from Hazard B?
    * A cause is modified in Hazard B?
    * Chad: -> Do nothing. This review is a manual process based on the HR contents.
        * -> In generated report, show which Hazards are going in and coming out.
* When deleting a cause (or anything for that matter), do you want some minimum requirements for what goes in the deletion reason?
    * Chad -> Not blank. Categories for deletion are not necessary. [#122](../issues/122)
* If you transfer a cause, do you want the owner to be editable?
    * *Feature:* Not necessary, but you should be able to move one cause to another HR if it's more appropriate.
* When a cause is transferred, what would you like to see displayed? Original description? Transfer notes only? Transfer notes + original description?
    * Show only: Title, Where it Came from, Comment, Jump To
* --> Chad: Initiate IT request for JIRA sandbox. May need to add NAMS request for IVV VPN access.

## Responses
* Make "Add New Cause" block collapsible [#127](../issues/127)
* Display deleted causes at the bottom in their own block. Give option to undelete. [#137](../issues/137)
* Add button to automatically renumber causes. [#128](../issues/128)
* When printing hazard docs, set reminder to automatically renumber. 
* Visual indication of a transferred cause
* Change which fields are displayed based on whether it is a transfer or not. [#126](../issues/126) [#132](../issues/132) [#145](../issues/145)
* Move a cause to a more appropriate hazard report

# From 4/23 demo
* What is the appropriate level of ownership for hazards? Cause level? Hazard level? Control level?
    * Hazard level, or cause level.
* Should controls have owners/responsible parties?
    * -> No.

# Other
* Should Causes and Controls and Verifications have a title?
** Cause - Yes. Controls & Verifications - no. 
* Does this system have any need for the Safety Litmus test support, or is it assumed that everything covered in here is post-litmus test? Do we need to track anything, like how it passed the litmus test and for what reason for metrics purposes?
* Is [[the list of common software contributors|https://github.com/FraunhoferCESE/HazardTrackingSystem/wiki/standards/NS871913C_E.docx]] from 8719.13C Appendix E useful?
* We have the option to do Wiki-style markup on text fields. Do you think this would be helpful? The downsides are: 
    1. not all fields may be appropriate, so people might get confused if they go to a text box and can't use wiki
    1. some control characters may trigger the wiki editing, like *
* HAMT VTL Verification Category - what is this? Is this necessary?
