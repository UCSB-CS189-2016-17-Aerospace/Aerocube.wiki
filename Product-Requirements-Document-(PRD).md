# Awesome Team Project Name Here – Product Requirements Document (PRD) #
**Team Name**: Your Fire Nation

**Authors**: Alex Thielk, Andrew Tran, Angel Ortega, Eric Swenson, Gustavo Cornejo

As specified by the [lecture slides](https://capstone.cs.ucsb.edu/cs189a/lectures/requirements.pdf).
***

## Introduction ##
### Problem Statement ###
Picosatellites require the positional information and attitude of neighboring picosatellites to maintain their formation. Ideally, this information should be calculated on-board with low latency and resource consumption (particularly power for the picosatellite). Therefore, the proposed solution is to use the on-board camera and process photos to identify other picosatellites based on their markings. In addition, information such as pose estimation and attitude should also be able to be determined.
### Technical Goals/Objectives ###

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
* As an operator, I want to see what the Aerocube has scanned in an image so that I can check to see if it is actually an Aerocube	
* Be able to view the results of a scan as well as the image input to the scan
* As an operator, I want to be able to check the web-app so that I can check relative attitude of other/all Aerocube
* As an external program, given authentication and/or other permissions, I want to be able to initiate a new scan
* As an operator, I want to use the web-app to access a backlog so that I can view a more verbose, detailed output of the Aerocube’s activity
* As an operator, authenticate to the web-app to be able to access information and modify settings
* As an operator, be able to use the web-app to visualize statistics via graphs, charts, etc.
* As an operator, be able to send an image to jetson via the web-app and have it scanned. 
* As an operator, be able to view the data base via the web-app.
    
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
