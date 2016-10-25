# Awesome Team Project Name Here – Product Requirements Document (PRD) #
**Team Name**: Your Fire Nation

**Authors**: Alex Thielk, Andrew Tran, Angel Ortega, Eric Swenson, Gustavo Cornejo

As specified by the [lecture slides](https://capstone.cs.ucsb.edu/cs189a/lectures/requirements.pdf).
***

## Introduction ##
### Problem Statement ###
Picosatellites require the positional information and attitude of neighboring picosatellites to maintain their formation. Ideally, this information should be calculated on-board with low latency and resource consumption (particularly power for the picosatellite). Therefore, the proposed solution is to use the on-board camera and process photos to identify other picosatellites based on their markings. In addition, information such as pose estimation and attitude should also be able to be determined.<br>  
Fiducial Markers will be placed on each face of the CubeSats.  These Markers will contain information about the face and ID of the CubeSat they are on.  Using that information coupled with the rotation skew and size of the marker we will calculate the quaternion for the CubeSat.  
### Technical Goals/Objectives ###
#### Base Goal ####
We plan to use a web application and flask server to simulate the picosatellites other systems.  Using these we will pass in pictures to the controller, which would then in turn pass it to the Image processor (IMP).  The IMP will search of the chilitags in the image and calculate pitch and attitude from the image.  These results will be sent back to the controller.  The controller will then send that data to our Data Base where it is accessible by the web app.  
#### Stretch Goals ####
* Apply TensorFlow machine learning to IMP to improve results

### Assumptions ###
   On-board camera will be able to take clear pictures.

## System Architecture Overview ##
   
### High-Level Diagram ###
[LucidChart Components Diagram](https://www.lucidchart.com/documents/view/b7732e94-bd1a-4f40-aeee-ecda0076bbef)
### User Interaction/Experience ###

## Requirements (Functional & Non-Functional) ##
* Given an Image it must scan for an AeroCube. If found calculate attitude and position.
* It needs to be able to distinguish each AeroCube from the others in its formation.
* Has a web-app interface to help with testing and monitoring.
* It needs to be able to scan an image in under 4 seconds.

### User Stories / Use Cases ###
* As an operator, I want to see what the acting AeroCube has scanned in an image so that I can check for the presence of other AeroCubes
* As an operator, I want to view the results of a scan as well as the image input to the scan so that I can visually compare the input and output of the program
* As an external program, given authentication and/or other permissions, I want to be able to initiate a new scan so that I can learn information about scanned/nearby AeroCubes
* As an operator, given authentication, I want to use the web-app to access information and be able to modify settings/parameters so that I can have an interface to the AeroCube's scanning capabilities
* As an operator, I want to use the web-app to access a backlog so that I can view more verbose, detailed output of the AeroCube's activity
* As an operator, I want to send an image to the AeroCube via the web-app so that I can scan images
* As an operator, I want to use the web-app to view the database and visualize statics through graphs and charts so that I can have a better understanding of the AeroCube scan results
    
### Prototyping Code ###
### Tests ###
### Metrics ###
Speed: pictures per second. <br />
Attitude accuracy: degrees from actual axis. <br />
search Accuracy: percent of correctly finding AeroCube in image. <br />
## System Models: Contexts, Sequences, Behavioral/UML, State ##

## Appendices ##
### Technologies Employed ###
* Firebase
* Flask server
* Chilitags
