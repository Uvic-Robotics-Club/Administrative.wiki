# Contents

1. [Overview](#1-overview)
2. [Components](#2-components)
3. [Wiring](#3-wiring)  
3.1. [Motor Drivers](#31-motor-drivers)  
3.2. [Arduino](#32-arduino)  
3.3. [Power](#33-power)  
4. [Future Development](#4-future-development)
5. [Setup Instructions](#5-setup-instructions)
# 1. Overview
The Runt Rover is the name for the club's mini-rover that is used by the Software Team to test out new features. It has six wheels and can be driven with a joystick. 
 
<img width="700" src="https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/software/runt_rover/runt_rover_photo.jpg">

# 2. Components
The Runt Rover will use the following components:

<img width="700" src="https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/software/runt_rover/runt_rover_diagram.png"><br>
|Image Num.| Name | Use | Information |
| -------- | ---- | --- | ----------- |
| 1 | [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) | Run Rover Scheduler | |
| 2 | [Arduino Nano](https://store.arduino.cc/usa/arduino-nano) | Control Motor Drivers | |
| - | [Nexus 6 Smartphone](https://www.gsmarena.com/motorola_nexus_6-6604.php) | Get GPS coordinates | |
| 3 | 6 x [Motor Driver](https://www.pololu.com/product/2960) | Control wheel motors |(BD65496MUV Single Brushed DC Motor Driver Carrier) |
| 4 | [Voltage Regulator](https://www.digikey.ca/en/products/detail/dfrobot/DFR0379/7087190?utm_adgroup=Evaluation%20Boards%20-%20DC%2FDC%20%26%20AC%2FDC%20(Off-Line)%20SMPS&utm_source=google&utm_medium=cpc&utm_campaign=Shopping_Product_Development%20Boards%2C%20Kits%2C%20Programmers_NEW&utm_term=&productid=7087190&gclid=EAIaIQobChMImfifgvLh6QIVeB-tBh32bALaEAQYASABEgJ4ZfD_BwE) | Reduce Dewalt battery voltage | (20W Adjustable DC-DC Buck Converter with Digital Display) DFR0379 |
| 5 | 12V Dewalt Drill Battery | Power wheel motors | |
| - | USB Power Bank | Power Arduino | |
| - | Webcam | Test video streaming | |
| - | Mini-rover arm | Test Schedulers | |

# 3. Wiring

## 3.1. Motor Drivers
Information on wiring the motor drivers is found on the [BD65496MUV motor driver page](https://www.pololu.com/product/2960). The motor drivers use the `PWM (MODE)` pin to select one of the two possible control interface modes (IN/IN or EN/IN). 

<img src="https://a.pololu-files.com/picture/0J6512.400.jpg?97e8cda0de4a4ef3d0e39d8596ebec00" height="150">


For our setup, we drive the `PWM (MODE)` pin high to select EN/IN mode. This allows the us to control the motor driver with a single PWM signal for speed and a single digital signal for direction.

<img src="https://a.pololu-files.com/picture/0J6514.600.jpg?1dac03ea919a7810f8e1552d43269ebb" height="300">


## 3.2. Arduino

| Wheel | Direction Pin | PWM Pin | 
| --- | --- | --- |
| Left rear | 2 | 3 |
| Left middle | 4 | 5 |
| Left front | 7 | 6 |
| Right rear | 8 | 9 |
| Right middle | 12 | 10 |
| Right front | 13 | 11 |

## 3.3. Power

The Dewalt battery will power the motors for each wheel. The USB Power bank will power the Arduino Nano.

# 4. Future Development
Currently, the Runt Rover receives its commands over USB from a laptop. The next steps in development are:
1. Put Raspberry Pi on rover and plug the Joystick into the Pi. At this step, the Runt Rover is still tethered by a USB cable.
2. Set up the Pi to receive commands remotely over WiFi from the Base Station laptop. The Runt Rover is no longer tethered by a USB cable.
3. Run the Scheduler on the Runt Rover and Base Station. This is similar to how the competition Rover will be set up.

The Runt Rover's components are taped down to the body, except the Dewalt battery which has its own 3D-printed case. The Mechanical Team is working on designing and printing cases for each component that will attach to the body.

<img width="700" src="https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/software/runt_rover/rover_3d.png">

# 5. Setup Instructions
Currently, the instructions to run the runt rover is inside the ROS-runt-rover repository