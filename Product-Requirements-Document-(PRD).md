# Awesome Team Project Name Here – Product Requirements Document (PRD)
**Team Name**: Your Fire Nation

**Authors**: Alex Thielk, Andrew Tran, Angel Ortega, Eric Swenson, Gustavo Cornejo

As specified by the [lecture slides](https://capstone.cs.ucsb.edu/cs189a/lectures/requirements.pdf).
***

## Introduction
### Problem Statement
Picosatellites require the positional information and attitude of neighboring picosatellites to maintain their formation. Ideally, this information should be calculated on-board with low latency and resource consumption (namely power, which would be particularly limited on picosatellites). Therefore, the proposed solution is to use the AeroCube and its on-board camera to retrieve photos and process them to identify other AeroCubes. Other AeroCubes will be identifiable via fiducial markers that will have information on the AeroCube's identification as well as its relative position and attitude.

Fiducial Markers will be placed on each face of the CubeSats.  These Markers will contain information about the face and ID of the CubeSat they are on.  Using that information coupled with the rotation skew and size of the marker we will calculate the quaternion for the CubeSat.  

### Technical Goals/Objectives ###
#### Base Goal ####
We plan to use a web application and flask server to simulate the picosatellites other systems.  Using these we will pass in pictures to the controller, which would then in turn pass it to the Image Processor (ImP).  The ImP will search of the chilitags in the image and calculate position and attitude from the image.  These results will be sent back to the controller.  The controller will then send that data to our Data Base where it is accessible by the web app.  
#### Stretch Goals
* Apply TensorFlow machine learning to ImP to improve results
* Process video of AeroCubes in order to track their movement

### Background
Picosatellites have not used computer vision algorithms for (a) identifying neighboring picosatellites and (b) estimating attitude and position of neighboring satellites. Because picosatellites are not retrieved from space to address power consumption concerns and maintenance, a picosatellite must utilize optimal power consumption to compute quality-standard attitude measures.

Computer Vision algorithms and Machine Learning algorithms have addressed the generic problem of object recognition, classification, localization, and 3D motion-tracking. However, a Computer Vision algorithm and Machine Learning algorithm applied to the specific purpose of estimating a picosatellite's attitude and identifying picosatellites in a cluster (at low power consumption), has not been performed. Provided with high computing power, past algorithms can now be performed at efficient speeds. Machine Learning algorithms. like Deep Neural Networks (DNNs), are now capable of processing on embedded computing devices such as a NVIDIA Jetson TX1.

Before the presence of deep learning in Computer Vision, object identification algorithms had high error rates (~20-30%). Computer Vision algorithms have the problem of disbursing responsibility to researchers, developers, and experts for constructing a feature set to correctly identify objects. However, considering that computers default to recognizing an image as a matrix of varying pixel densities, the developers of a Computer Vision feature set are constrained to identify features that can predict images based off pixel densities in a matrix. Having a human construct object classification algorithms using pixel density features is not intuitive for unique objects.

Now, alternative approaches to predict behavior from pixel densities exist. A subsidiary of Machine Learning, Deep Learning allows for a computer to learn to construct computer vision features for classifying an object. With iterations in Deep Learning, Deep Learning algorithms can correctly identify objects at human performance levels (~5% error rate). Adapting this Deep Neural Network model to picosatellites for the purpose of optimal pose estimation and picosatellite identification has not been performed. This multivariate objective of measuring attitude and identifying picosatellites at low power consumption with deep learning and computer vision algorithms on a small embedded computing device provides a large step in learning to solve complex problems on increasingly small and powerful devices.

### Assumptions
* On-board camera will be able to take pictures at a 60 degree FOV
* Fiducial markers may only be up to 3 cm by 3 cm
* Neighboring AeroCubes will be about 1 m away from camera

## System Architecture Overview
### High-Level Diagram
[LucidChart Components Diagram](https://www.lucidchart.com/documents/view/b7732e94-bd1a-4f40-aeee-ecda0076bbef)
### Components
**Image Processing** (ImP) - given image input, responsible for "scanning" the image and returning information about identified AeroCubes and their relative position and attitude

**Controller** - instantiated whenever a scan occurs, and responsible for passing parameters to ImP as well as passing ImP's output back to whatever called it; additionally, also responsible for interacting with the database controller to persist the results

**Database Controller** (DB Controller) - abstracts calls to the database for the controller

**Server** - accepts requests (e.g., images and parameters) from the web app and forwards them to the controller; serves in place of other components on the Jetson, which would be interacting with the controller in practice

**Web App** - serves as a human-friendly, graphical interface to the scanning capabilities of the ImP; queries the database directly instead of going through the database controller
### User Interaction/Experience

## Requirements (Functional & Non-Functional)
### Functional
* Given an image, the program should be able to identify fiducial markers (placed on AeroCubes)
* Having identified a fiducial marker, the program should be able to read the ID of the AeroCube encoded onto the marker
* Having identified a fiducial marker, the program should be able to calculate attitude and position
* Web app interface will allow for access to the image scanner, especially for testing and monitoring
### Non-Functional
* Program needs to be able to scan an image and compute information about identified fiducial markers in under 4 seconds
* Image processing should be able to run under a defined threshold of power consumption

### User Stories / Use Cases ###
* As an operator, I want to see what the acting AeroCube has scanned in an image so that I can check for the presence of other AeroCubes
   * Acceptance case: ImP should be able to accept image input and return information about identified AeroCubes and their relative position and attitude
* As an operator, I want to view the results of a scan as well as the image input to the scan so that I can visually compare the input and output of the program
   * Acceptance case: interface on web app should include option to view original image and ImP output simultaneously (e.g., either on adjacent displays, or with information overlaid on image)
* As an external program, given authentication and/or other permissions, I want to be able to initiate a new scan so that I can learn information about scanned/nearby AeroCubes
   * Acceptance case: controller API should allow for other programs to call it with parameters
* As an operator, given authentication, I want to use the web-app to access information and be able to modify settings/parameters so that I can have an interface to the AeroCube's scanning capabilities
   * Acceptance case: web app should allow an operator to modify controller settings/parameters
* As an operator, I want to use the web-app to access a backlog so that I can view more verbose, detailed output of the AeroCube's activity
   * Acceptance case: web app should contain way to view any logs generated by the programs on the AeroCube
* As an operator, I want to send an image to the AeroCube via the web-app so that I can scan images
   * Acceptance case: web app should allow an operator to upload an image for ImP scanning
* As an operator, I want to use the web-app to view the database and visualize statics through graphs and charts so that I can have a better understanding of the AeroCube scan results
   * Acceptance case: web app should have interface for operator to view database information in visually appealing way
    
### Prototyping Code
### Tests
### Metrics
* Speed: pictures per second
* Attitude accuracy: degrees from actual axis
* Search Accuracy: percent of correctly finding AeroCube in image

## System Models: Contexts, Sequences, Behavioral/UML, State

## Appendices
### Technologies Employed
* [Firebase](https://firebase.google.com/docs/database/) - NoSQL database using JSON to persist data
* [Flask Server](http://flask.pocoo.org/) - lightweight Python server
* Image Processing
   * [Chilitags](https://github.com/chili-epfl/chilitags) - robust fiducial marker library in C++ with pose estimation
   * [ArUco](http://www.uco.es/investiga/grupos/ava/node/26) - fiducial marker library in C++ with [pose estimation](http://docs.opencv.org/3.1.0/d5/dae/tutorial_aruco_detection.html)
   * [Python ArUco](https://github.com/fehlfarbe/python-aruco) - Python wrappers for ArUco library
* GPU Computation
   * [NVIDIA CUDA](http://www.nvidia.com/object/cuda_home_new.html) - parallel computing platform
   * [PyCUDA](https://developer.nvidia.com/pycuda) - Python wrapper for CUDA functions with [minimal overhead](https://pypi.python.org/pypi/pycuda)
