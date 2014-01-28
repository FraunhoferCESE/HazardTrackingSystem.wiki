# Data elements from existing hazard report forms

## [[NASA ELV Payload Safety Hazard Report Instructions - NF 1825|https://github.com/FraunhoferCESE/HazardTrackingSystem/wiki/standards/NF1825 - ELV Payload Safety Hazard Report.pdf]]
1. __Hazard report number__ - Identification of the HR number unique to the hazard title and Hazard Report. The number shall start with the year (two digit format) followed by the sequential numbering of specific Hazard Reports (two digits) followed by the first three letters of the payload project's acronym. For example, using the project MAVEN spacecraft, the corresponding number would be 13-01-MAV.
1. __Initiation date__ - Enter the data of preparation of the HR. Use the month, day and year format (MM/DD/YYYY)
1. __MISSION/PAYLOAD PROJECT NAME__: Enter the mission name (acronyms are acceptable) for which the HR is being written.
1. __PAYLOAD SYSTEM SAFETY ENGINEER__: Enter name, affiliated organization, email address and phone number of the payload system safety engineer drafting or responsible for the HR.
1. __REVIEW PHASE__: Check the appropriate safety review phase number.
1. __SYSTEM/SUBSYSTEM__: Identify the system/subsystem within the payload. Any system details needed for a complete understanding of the system should be in the system description section of the payload
Safety Data Package. Drawings and schematics should have relevant
components labeled with levels of control and inhibits numbered.
    
    Combining System/Subsystems: System/Subsystem definitions should not cause subdivision of HR's. For example, the following two hazard titles address the same hazard but were incorrectly put on separate HR's because causes and controls were in separate subsystems.

        Subsystem        Hazard
        Electrical       “Inadvertent deployment of solar array caused by Electrical Components Failures”
        Ordnance         “Inadvertent deployment of solar array caused by Pyrotechnic Firing”

    The required approach is to have one hazard title (and one report) for each hazard regardless of the number of subsystems or procedures involved. In this case, the appropriate HR title is “Inadvertent deployment of solar array.”

    The following is a suggested listing of systems with some of their typical subsystems. Other system and subsystem listings may be used as well.

        System                       Subsystem
        Structure                    (A/B Clampband)
        Power                        (Battery, Solar Arrays, Electrical Distribution)
        Communications               (Antennas, HGA)
        Propulsion
        Guidance and Control         (Reaction Wheels)
        Instrument                   (Impact Boom, Doors, SWAVES Antennas)
        Ordnance
        Hazardous Materials
        GSE Electrical Materials
        GSE Mechanical Materials
        System Interfaces            (S/C, Human, Facility)
        Environmental
        Ionized Radiation
        Non-Ionized Radiation
        Propellants
        Mechanical
        Electrical/Electronics
        Human Factors
1. __HAZARD GROUP__: Include a description in terms of one or more generic hazards, such as fire/explosion, impact, or toxic (see list below).

    During the analytical process to identify hazards, the payload organization should attempt to define the hazards in terms of the hazard groups listed below. The difficulty with such lists is that there is considerable overlap between some hazard groups, and assignment of some unsafe act or condition to any one group is arbitrary. What is important is that potentially hazardous items or conditions are identified, described, and tracked through the safety review process.

    This is a summary listing of the hazard groups:

        Acceleration - Any mass that undergoes a change in speed or direction with enough force to damage equipment or personnel. This includes acceleration due to gravity.
        Asphyxiation - Any condition capable or displacing the oxygen content in air below 19.5%.
        Contamination - Release of gas, vapor, fluid, or particulate matter that is detrimental to personnel or spacecraft.
        Corrosion - Any condition capable of causing corrosion and degradation to the equipment, spacecraft, or personnel.
        Electrical - Exposure to any “live” electrical circuit causing shock, burn, or ignition of combustibles, and electrostatic discharge.
        Fire/Explosion - Initiation of flammable or explosive material.
        Impact - Contact with an object with enough force to cause damage or injury.
        Injury or Illness - Any condition that causes injury or illness to the personnel.
        Noise - Personnel exposure to noise that can cause an involuntary reaction, interference with communications, or damage to hearing.
        Pressure - Over-pressurization or container rupture causing whipping, fragments, or blast material.
        Ionizing Radiation - Exposure to radioactive material harmful to personnel.
        Non-Ionizing Radiation - Exposure of personnel and equipment to radio frequency sources, laser, and ultra violet, infrared, or intense visible light.
        Temperature - Departure above or below normal temperatures that can cause skin burns, structural degradation, or equipment malfunction.
        Toxic - Materials that pose hazards of health effects, fires and explosions, or reactivity.

    Separation of Hazards: Subdivide the suggested hazard title (and report) if more appropriate for your payload. For example, one suggested common hazard is “Inadvertent release of hazardous materials.” Payloads that contain several hazardous materials that are controlled differently may find that grouping these into a single HR is cumbersome. Therefore, an equivalent approach could be to have two HR's as shown below:
    1. “Inadvertent release of LOX”
    1. “Inadvertent release of Hydrazine”
1. __DATE__: Insert the date completed or revised using the (MM/DD/YYYY) format.
1. __APPLICABLE SAFETY REQUIREMENTS__: The detailing of safety requirements on the HR indicates what requirements are to be satisfied within the hazard controls. These requirements should be specified by document number and title, section/paragraph/sub-paragraph. In addition to listing safety requirements used to control the hazard, provide other requirements used as controls.
1. __HAZARD TITLE__: The title should include a brief descriptive reference to the hazard to be addressed in the HR.
10. __HAZARD CATEGORY & RISK LIKELIHOOD++: Mark the appropriate block for hazard category and risk likelihood (critical, catastrophic, marginal or negligible/frequent, reasonably probable, occasional, remote, extremely improbable) using the definitions provided in the figure below which is available in NASA-STD 8719.24 (Volume 1, figure 3.2) as well as AFSPCMAN 91-710.
    [[/images/riskmatrix.png]]
