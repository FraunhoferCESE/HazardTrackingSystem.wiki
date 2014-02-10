[[Use cases]]

### Requirements
* [SSS-011] "The provider shall trace, and maintain currency of, the relationships between software safety
requirements and software-related system hazards, controls, conditions, and events."
    - "The relationship of software safety requirements to hazards, controls, conditions and events is usual kept in the hazard or safety report and in the requirements document..."
*[SSS-030] "The provider shall trace the identified safety critical software discrepancies, problems, and
failures to the associated system-level hazard, FMEA or fault tree event (Requirement). [SSS-030] This could drive an update if a new contribution or control has been identified or a hazard report or reliability analysis needs to be modified as a result of the DR/PR."
* [SSS-046] "From the software design analysis, the provider SMA shall assure and concur that the identified
software-related hazards, conditions and events, are complete and the associated controls or inhibits are in the updated data products (Requirement). [SSS-046]" 
* [SSS-049] "Based on the code analysis (referenced above), the provider shall update in the appropriate data
products such as system safety analysis, requirements document, design document and verification document, any new and any changed software-related hazards, conditions, or events, along with the associated controls, mitigations, or inhibits (Requirement). [SSS-049]"
* [SSS-050] "Based on the code analysis (referenced above), the provider SMA shall concur with any new and
any changed software-related hazards, conditions, or events, along with the associated controls,
mitigations, or inhibits in updated data products (Requirement). [SSS-050]"
* [SSS-060] "The provider SMA shall ensure that any newly identified software contributions to hazards,
event, or conditions found during testing are updated in the system safety data package (Requirement). [SSS-060]"
* [SSS-061] "The provider shall collect the objective evidence (i.e., artifacts) that verifies the requirements within this Standard, the provider unique software safety requirements, safety features incorporated into the design, and any additional software safety requirements imposed by the contract, MOU, or MOA have been met (Requirement). [SSS-061]"
    - "Evidence of the following are evaluated as part of the acceptance process: .... b. All controls for hazards, conditions, or events that require software implementation have been identified and properly implemented."


### Questions
* Does this system have any need for the Safety Litmus test support, or is it assumed that everything covered in here is post-litmus test? Do we need to track anything, like how it passed the litmus test and for what reason for metrics purposes?
* Is [[the list of common software contributors|https://github.com/FraunhoferCESE/HazardTrackingSystem/wiki/standards/NS871913C_E.docx]] from 8719.13C Appendix E useful?
* We have the option to do Wiki-style markup on text fields. Do you think this would be helpful? The downsides are: 
    1. not all fields may be appropriate, so people might get confused if they go to a text box and can't use wiki
    1. some control characters may trigger the wiki editing, like *
* HAMT VTL Verification Category - what is this? Is this necessary?

### Other
* The [[Facility System Safety Guidebook|https://github.com/FraunhoferCESE/HazardTrackingSystem/wiki/standards/NASA STD 8719.7 part 7 - Faciliy System Safety Guidebook.pdf]] notes four types of hazards. (Note: These aren't really hazards or types of hazards, but rather general categories of software causes of hazards.)
    1. An undesired signal causes an unwanted event in the system functional process.
    1. An undesired signal causes an out-of-sequence event.
    1. An undesired signal prevents the occurrence of a needed event.
    1. An undesired signal causes an event that in magnitude or direction is out of tolerance.
* [[Software Safety Guidebook|https://github.com/FraunhoferCESE/HazardTrackingSystem/wiki/standards/NASA GB 8719.13 - Software Safety Guidebook.pdf]] 
    * 2.1.2 "Software, by itself, cannot injure you. But software does not exist by itself. It operates in an electronic system (computer) and often controls other hardware. Software is hazardous if it can directly lead to a hazard or is used to control a hazard.
        - Hazardous software includes all software that is a hazard cause.
        - Is a hazard control.
        - Provides information upon which safety-critical decisions are made.
        - Is used as a means of failure/fault detection."
    * 2.1.3 "In summary, software is safety-critical if it performs any of the following:"
        - Controls hazardous or safety-critical hardware or software.
        - Monitors safety-critical hardware or software as part of a hazard control.
        - Provides information upon which a safety-related decision is made.
        - Performs analysis that impacts automatic or manual hazardous operations.
        - Verifies hardware or software hazard controls.
        - Can prevent safety-critical hardware or software from functioning properly."
    * [[/images/hazardAnalysis.png]]
    * 2.3 "System hazard controls should be traceable to system requirements. If controls identified by the PHA are not in the system specification, safety requirements to control the hazards should be added to that document, to assure that the software specification derived from the system specification will include the necessary safety requirements."
    * F.3 "Typical elements in a hazard report are:
        - **Hazard Description**. This describes a system hazard, such as an uncontrolled release of energy resulting in a mishap.
        - **Safety Requirement**. This can be a hardware or software requirement and is usually a system level requirement. It can result in further flow-down to software functionality by identifying software Hazard Controls as described below.
        - **Hazard Cause**. This is usually a fault or defect in hardware or software. Software causes include:
            - Failure to detect a problem
            - Failure to perform a function
            - Performing a function at the wrong time, out of sequence, or when the program is in the wrong state
            - Performing the wrong function
            - Performing a function incompletely
            - Failure to “pass along” information or messages
        - **Hazard Control**. This is usually a design feature to control a hazard cause. The hazard control should be related to the applicable safety requirements cited by the hazard report. For example, where independence and fault tolerance are required, the hazard control block describes how the design meets these requirements.
        - **Hazard Detection Method**. This is the means to detect imminent occurrence of a hazardous condition as indicated by recognizing unexpected values of measured parameters.
        - **Safety Verification Method**. This identifies methods used to verify the validity of each Hazard Control. These methods include analysis, test, demonstration or inspection.
        - **Status of Verification**. This identifies scheduled or actual start and completion dates of each verification item, and if the item is open or closed.
