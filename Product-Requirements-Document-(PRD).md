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
### User Interaction/Experience ###

## Requirements (Functional & Non-Functional) ##
* Given an Image it must scan for an AeroCube. If found calculate attitude and position.
* It needs to be able to distinguish each AeroCube from the others in its formation.
* Has a web-app interface to help with testing and monitoring.
* It needs to be able to scan an image in under 4 seconds.

### User Stories / Use Cases ###
As a user I want to see what the AeroCube has scanned from the image so I can check if it is actually an AeroCube.<br />
As a user I want to be able to check the web app and see relative attitudes and positions of other AeroCubes to see if they are in position.<br />
    
### Prototyping Code ###
### Tests ###
### Metrics ###
Speed: pictures per second. <br />
Attitude accuracy: degrees from actual axis. <br />
search Accuracy: percent of correctly finding AeroCube in image. <br />
## System Models: Contexts, Sequences, Behavioral/UML, State ##

## Appendices ##