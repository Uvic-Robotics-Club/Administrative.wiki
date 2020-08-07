# Contents
1. [OpenCV](#1-opencv)  
1.1. [Install with Visual Studio](#11-install-with-visual-studio)  
1.2. [Install Extra Modules](#12-install-extra-modules) 
2. [Hardware](#-hardware)
3. [Aruco Markers](#3-aruco)  
3.1. [General info](#13-general-info)  
3.2. [CIRC info](#14-circ-info)  

# 1. OpenCV

## 1.1. Install with Visual Studio

## 1.2. Install Extra Modules
* https://putuyuwono.wordpress.com/2015/04/23/building-and-installing-opencv-3-0-on-windows-7-64-bit/

# 2. Hardware

# 3. ArUco Markers

ArUco markers (which stands for "Augmented Reality University of Cordoba") are binary square fiducial markers that are used for augmented reality applications. For example, if you print off one of these markers on paper then you can use a camera detect their position and identify the which marker it is.

<img height="200" src="https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/software/camera_vision/aruco_marker_example.jpeg">
<img height="200" src="
https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/software/camera_vision/aruco_marker_example2.png">


## 3.1. General info

Each ArUco marker has either a black or white border surrounding the marker and the rest of the marker is divided into a grid. The markers can vary in size from a 4x4 bit marker to a 7x7 bit marker. Each block in the marker is black (0) or white (1) and is used to determine the id of the marker. 
The predefined dictionaries in the opencv ArUco module contain a varied amount of markers (50/100/250/1000) and can only detect and id markers of a certain size. For example, the predefined dictionary "DICT_6X6_50" only reads 6x6 bit markers with marker ids from 0-49. Lower dictionary sizes and higher marker sizes increase the inter-marker distance which determines the error detection and correction capabilities of the dictionary. (So keep that in mind when choosing the dictionary). More info on ArUco markers and the basic code for marker detection and identification can be found: 
* https://docs.opencv.org/trunk/d5/dae/tutorial_aruco_detection.html#:~:text=Concretely%2C%20this%20dictionary%20is%20composed,of%206x6%20bits%20(%20DICT_6X6_250%20).

## 3.2. CIRC info

From the pictures and the videos it looks like the ArUco markers are 6x6 bit markers. However, according to the autonomous guidelines on the CIRC website it has stated "For tasks requiring fine waypoint accuracy, identification of objects, or interaction with objects, the waypoint or object will be designated using an ArUco machine vision marker. The size, location, dictionary, and identification number of these markers will be posted along with the detailed task drawings." So choose the dictionary needed accordingly.

<img height="200" src="
https://github.com/Uvic-Robotics-Club/Administrative/blob/master/wiki_images/software/camera_vision/aruco_marker_rover.png">
