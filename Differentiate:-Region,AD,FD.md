# Region vs AD vs FD


## Region
Region protects against:

🌍 Geographical problems

Example: You might use another Region for disaster recovery.


## AD (Availability Domain)
AD protects against:

🏢 Major infrastructure/data-center-level failures

Resources in separate ADs are designed to have stronger isolation from failures affecting an individual AD.


## FD (Fault Domain)
FD protects against:

🖥️ Hardware failures and maintenance events

Resources in separate FDs within an AD are placed on separate physical hardware/infrastructure to reduce correlated failures.
