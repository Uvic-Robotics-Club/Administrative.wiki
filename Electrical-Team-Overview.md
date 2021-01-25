# Contents 
0. [Electrical Wiki Readme](#0-Electrical-Wiki-Readme)
1. [Electrical System Overview](#1-Electrical-System-Overview)
2. [Drive Train](#2-Drivetrain)
3. [H-Bridges](#3-H-Bridges)
4. [Electrical Work Update Summer 2020](#4-Electrical-Work-Update-Summer-2020)
5. [Arm Overview](#5-Arm-Overview)
6. [Physical Chassis](#6-Physical-Chassis)
7. [Fall 2020 Status](#7-Fall-2020-Status)
8. [Discussion Needed](#8-Discussion-Needed)
9. [Links](#9-Links)

# 0. Electrical Wiki Readme
This is where the general topics for electrical related things will be posted. 
This wiki page will contain diagrams and main design decisions. If a new decision for 
the current build changes an old one, i.e. new decision on type of board to use/circuit etc., send the old notes to the [Archive wiki page](https://github.com/Uvic-Robotics-Club/Administrative/wiki/Archive) and add a date stamp.
This way only relevant information will be on the wiki and this will hopefully avoid confusion in 
the future.

For now please use this type of structure for the wiki:
- post links to drive contents where active discussion and notes are stored under a relevant heading
- add diagrams that are useful for an overview of the current design process for members to easily
understand the current thought process at a glance

The use of this wiki is to make navigation far less clunky and confusing, especially for new members to find information and understand how different parts are connected and the logic behind design decisions. I found that the drive is clunky and confusing with all the different folders and outdated files in them. I myself would have like this wiki when I joined so I hope it makes the club easier to stay in touch with.

# 1. Electrical System Overview
This will contain block diagrams and other information pertaining to the electrical system at a top level overview.
## 1.1 Overview Wiring Diagram
![System Overview](https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/electrical/System_Overview.PNG)
_An old electrical block diagram for the system with the power system and micro controller layout will be updated to reflect design changes_
* 12v and 5v regulator are changing, trying a design with H-bridges

_The current Rover Pinout diagram_
[Link Text](https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/electrical/RoverPinOuts.pdf)

[Link to diagram file to update when needed](https://drive.google.com/file/d/1Fu3uRRltC3xhZLvgtYhmV2l1GkE0Vu-y/view?usp=sharing)

# 2. Drivetrain
This is where all work related to the [drivetrain](https://github.com/Uvic-Robotics-Club/Administrative/wiki/Drivetrain) will be stored

# 3. H-Bridges
Currently, the electrical team is designing custom H-bridges for the DC motors in the base and arm of the rover [H-bridge](https://drive.google.com/drive/folders/1ed6n7545uJat1UMME45FoMKGFkKC1W4G). For the upcoming 2021 Canadian International Rover Competition, the electrical team plans to use the Cytron MD10C to drive the motors.

# 4. Electrical Work Update Summer 2020
1. Battery Decision
- [Battery And Power](https://github.com/Uvic-Robotics-Club/Administrative/wiki/Battery-And-Power)
2. Power Protection System
- [Battery And Power](https://github.com/Uvic-Robotics-Club/Administrative/wiki/Battery-And-Power)
3. Microcontroller
- [Microcontroller](https://github.com/Uvic-Robotics-Club/Administrative/wiki/Microcontroller)
4. USB connectors
- [miscellaneous and external devices](https://github.com/Uvic-Robotics-Club/Administrative/wiki/Miscellaneous-sensors-and-external-devices)
5. Future action
- look at projects similar to this rover to see what they use as a battery source

# 5. Arm Overview
[This](https://github.com/Uvic-Robotics-Club/Administrative/wiki/Arm-Overview) is where all the work related to the arm will be stored

# 6. Physical Chassis
- Reference ground for the 3 or 5 V electronics, I think it was suggested to use a screw before

# 7. Winter 2021
Tasks:
1. Test Motor drivers and motors to find max current
2. Insert Battery Management System to regulate voltage in rover:
- Add 5v buck convertor for Control systems
- Add 12v buck convertor for motor systems
3. Find Battery to power rover (Lithium ion batteries 24-36v)
4. Connect Raspberry Pi to Arduino Mega's via I2C or a USB ports 
 
# 8. Links
- [Electrical Git page](https://github.com/Uvic-Robotics-Club/Electrical)
- [Component order list](https://docs.google.com/spreadsheets/d/1Xy-jlrHueQdzFdEe26TlnnoYjkyM97GXvOiW-R4PnSo/edit?usp=sharing) this is the document to add new parts that we want to order with a link to where they are found