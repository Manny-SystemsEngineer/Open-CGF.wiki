# High-level Design
Open-CGF is an open-source conflict simulator inspired by the USA's Department Of Defence (DOD) [Mission Command](https://missioncommand.github.io/). It is intended to provide a generic platform for interfacing with other DIS systems.

![Mission Command Logo](https://missioncommand.github.io/img/shake-350.png)

Diagrams are created using [Sketchboard](https://sketchboard.me/hAIVdVZyvyHE#/).

![High-Level Architecture](https://github.com/Manny-SystemsEngineer/Open-CGF/blob/master/High-Level-Diagram.png)


## Components
### DIS Interface
The Distributed Interactive Simulation (DIS) protocol is a simulation communication standard that is used by Open-CGF to operate with other simulators. DIS is a broadcast protocol, based around PDUs (Packet Data Units). A slightly dated introduction by the Australian DOD can be found [here](https://www.researchgate.net/profile/Lucien_Zalcman/publication/27254323_What_Distributed_Interactive_Simulation_DIS_Protocol_Data_Units_PDU_should_My_Australian_Defence_Force_Simulator_have/links/58d9845ca6fdccca1c4bff5d/What-Distributed-Interactive-Simulation-DIS-Protocol-Data-Units-PDU-should-My-Australian-Defence-Force-Simulator-have.pdf). To implement DIS in Open-CFG a third-party package will be used.

[Open-DIS](http://open-dis.sourceforge.net/Open-DIS.html) is an open-source Java package that allows publishing and receiving of DIS PDUs. Alongside this, an internal parser will be used to interpret the DIS PDUs into a format that can be used by the internal logic of Open-CGF's simulation.

The diagram below highlights the key components of the DIS interface in Open-CFG:

![DIS Interface diagram](https://github.com/Manny-SystemsEngineer/Open-CGF/blob/master/DIS-Interface-Diagram.png)


### Visualisation
[NASA Worldwind](https://worldwind.arc.nasa.gov/java/)

Note: this is only supported on Windows operating systems, however, it runs on our Linux systems with no issues

Visualisation will be via MIL-STD 2525 iconography provided by either NASA Worldwind or the DOD Mission Command's [MIL-STD 2525 Java rendering libary](https://github.com/missioncommand/mil-sym-java)


### Terrain Server
_`Place holder`_


### Entities
Entities are run in their own threads that model their own status. They push out their status to the visualisation component. This is currently done via a simple queue, but in the future will be done via a separate thread and a DIS connection.
# Detailed Design
## Package Structure
_'Place holder'_

## Classes
_'Place holder'_

## Interfaces
_'Place holder'_