# Awesome Team Project Name Here – Product Requirements Document (PRD)
**Team Name**: Your Fire Nation

**Authors**: Alex Thielk, Andrew Tran, Angel Ortega, Eric Swenson, Gustavo Cornejo

As specified by the [lecture slides](https://capstone.cs.ucsb.edu/cs189a/lectures/requirements.pdf).

### Table of Contents
1. [Introduction](#introduction)
   * [Problem Statement](#problem-statement)
   * [Technical Goals/Objectives](#technical-goalsobjectives)
      * [Base Goal](#base-goal)
      * [Stretch Goals](#stretch-goals)
   * [Assumptions](#assumptions)
   * [Background](#background)
2. [System Architecture Overview](#system-architecture-overview)
   * [High-Level Diagram](#high-level-diagram)
   * [Components](#components)
   * [User Interaction and Design](#user-interaction-and-design)
3. [Requirements (Functional & Non-Functional)](#requirements-functional--non-functional)
   * [Functional](#functional)
   * [Non-Functional](#non-functional)
   * [User Stories / Use Cases](#user-stories--use-cases)
   * [Prototyping Code/Tests](#prototyping-codetests)
   * [Metrics](#metrics)
4. [System Models](#system-models)
   * [UML Diagram](#uml-diagram)
   * [Component APIs](#component-apis)
   * [Use Cases and Operators](#use-cases-and-operators)
   * [System Sequence Diagram (Primary Flow)](#system-sequence-diagram)
   * [System State](#system-state)
5. [Appendices](#appendices)
   * [Disambiguation](#disambiguation)
   * [Technologies Employed](#technologies-employed)
   * [Glossary / Style Guide](#glossary--style-guide)
   * [Meeting Documents](#meeting-documents)

***

## Introduction
### Problem Statement
Picosatellites require the positional information and attitude of neighboring picosatellites to maintain their formation. Ideally, this information should be calculated on-board with low latency and resource consumption (namely power, which would be particularly limited on picosatellites). Therefore, the proposed solution is to use the AeroCube and its on-board camera to retrieve photos and process them to identify other AeroCubes. Other AeroCubes will be identifiable via fiducial markers that will have information on the AeroCube's identification as well as its relative position and attitude.

Fiducial Markers will be placed on each face of the AeroCubes.  These markers will contain information about the face and ID of the AeroCube they are on.  Using that information coupled with the rotation, skew, and size of the marker will allow the calculation of the quaternion of the AeroCube (or more generally, the relative position and attitude of the AeroCube).

In addition, it is also necessary to approach the problem with a highly modular design patterns; we do not have much of any information as to the potential ways that our deliverables would be incorporated into the actual processes running on an AeroCube, nor how those processes might be implemented. As a result, we need to provide effective interfaces for the use of the applications we write. 

### Technical Goals/Objectives ###
#### Base Goal ####
* Use a web application and Flask server to simulate the AeroCube's other systems, namely the output of the camera module
* Pass in images to the controller, which then passes on those pictures and any additional parameters to the Image Processing (ImP) component
* Scan images using the Image Processing component to identify fiducial markers (and consequently, other AeroCubes), and return information on their IDs, position, and attitude
* Persist information from the Image Processing process by having the controller pass an event to the Internal Storage component.
* Send information to outside sources by having the controller pass an event to the External Communication module

#### Stretch Goals
* Apply TensorFlow machine learning to ImP to improve results
* Process video of AeroCubes in order to track their movement
* Use the web application to access the database in order to query for and visualize information
* Handle alternate flows that result from degraded or impaired image quality

### Assumptions
* Images will be taken with a 60 degree FOV
* Fiducial markers may only be up to 3 cm by 3 cm
* Neighboring AeroCubes will be approximately 1m away from camera

### Background
Satellites require maintenance for fueling, updates, and repairs. Astronauts undergo missions to service these satellites, via manual retrieval from a shuttle or remote communication from a shuttle. The former maintenance method is costly, limited to high-priority space objects in orbit, and do not use autonomous algorithms for removing labor from the astronaut. Orbital communication from a shuttle to a satellite is often unreachable[6]. To address power consumption concerns and maintenance, a satellite must utilize optimal power consumption to compute quality-standard attitude measures. 

Swarms of picosatellites are now being prototyped to address these maintenance problems [6]. Theory has proposed using swarms of picosatellites to track and tether space objects in a network [6]. Space tethering has created solutions for momentum exchange, formation flying, propulsion, creating electromagnetic and kinematic generators, studying orbital plasma dynamics, and ‘tidal stabilization’ (i.e., gravity gradient stabilization) [9]. Space tethering researchers have hypothesized the potential creation for a class of ‘Space Elevators’ for moving orbital-objects across altitudes[9]. In 2007, a space tethering experiment, Multi-Application Survivable Tether (MAST), deployed a swarm of CubeSats (three geosynchronous CubeSats) in space to study tether survivability. Other notable attempts (successful, active, failed, or destroyed) include: ‘Vegan Flight Maid’ for communication research, and GeneSat-1 for biological research and technology advances [8]. A CubeSat deployment (AAU CubeSat), most applicable for the purpose of creating an attitude control system with cameras, was launched by the Aalborg University in Denmark on June 30, 2003 [1]. The mission was only partially successful; upon orbit, the CubeSats were unable to send and receive communication, and the battery had failed after a month.

One approach in improving spacecraft autonomy lies in Computer Vision and Machine Learning algorithms. These algorithms have addressed the generic problem of object recognition, classification, localization, and 3D motion-tracking. Computer Vision has already been utilized as a technique in various aerospace missions, including allowing a robotic servicer spacecraft to identify a satellite's features in a gamut of lighting conditions in the Robotic Refueling Mission (RRM) Vision Task [7].

Picosatellites have not traditionally used computer vision algorithms for (a) identifying neighboring picosatellites and (b) estimating attitude and position of neighboring satellites. Because picosatellites are not retrieved from space due to power consumption concerns and maintenance, a picosatellite must utilize optimal power consumption to compute quality-standard attitude measurements. However, provided with high computing power, past algorithms can now be performed at efficient speeds. Machine Learning algorithms, like Deep Neural Networks (DNNs), are now capable of processing on embedded computing devices such as the NVIDIA Jetson TX1 running a 256 CUDA core Maxwell GPU. The architecture advances in high performance CUDA computing of merely the last three or four years have simultaneously allowed for significant efficiency gains as well as smaller performance gains. 

Before the presence of deep learning in Computer Vision, object identification algorithms had high error rates (~20-30%)[5]. Computer Vision algorithms have the problem of dispersing responsibility to researchers, developers, and experts for constructing a feature set to correctly identify objects [1][3]. However, considering that computers default to recognizing an image as a matrix of varying pixel densities, the developers of a Computer Vision feature set are constrained to identifying features that can predict images based off pixel densities in a matrix [3]. Human-developed object classification algorithms using pixel density features are not intuitive for uniquely shaped or structured objects.

Now, alternative approaches to predict behavior from pixel densities exist. A subsidiary of Machine Learning, Deep Learning allows for a computer to learn to construct computer vision features for classifying an object. With iterations in Deep Learning, Deep Learning algorithms can correctly identify objects and perform classification tasks at human performance levels (~5% error rate) [2][4][5]. Adapting this Deep Neural Network model to picosatellites for the purpose of optimal pose estimation and picosatellite identification has not been performed. This multivariate objective of measuring attitude and identifying picosatellites at low power consumption with deep learning and computer vision algorithms on a small embedded computing device provides a large step in learning to solve complex problems on increasingly small and powerful devices.

---

[1] Alminde, Lars, Morten Bisgaard, Dennis Vinther, Tor Viscor, and Kasper Ostergard. "Educational value and lessons learned from the aau-cubesat project." In _Recent Advances in Space Technologies, 2003. RAST'03. International Conference on. Proceedings of_, pp. 57-62. IEEE, 2003.

[2] Amodei, Dario, Rishita Anubhai, Eric Battenberg, Carl Case, Jared Casper, Bryan Catanzaro, Jingdong Chen et al. "Deep speech 2: End-to-end speech recognition in english and mandarin." arXiv preprint arXiv:1512.02595 (2015).

[3] Graduate Summer School: Deep Learning, Feature Learning "Deep Learning, Self-Taught Learning and Unsupervised Feature Learning (Part 1 Slides1-68; Part 2 Slides 69-109)" <http://helper.ipam.ucla.edu/publications/gss2012/gss2012_10595.pdf>

[4] Han, Tony. "Around the World in 60 Days: Getting Deep Speech to Work in Mandarin." Around the World in 60 Days: Getting Deep Speech to Work in Mandarin. Baidu Inc, Feb. 2016. Web. 26 Oct. 2016. <http://svail.github.io/mandarin/>.

[5] Huang, Jen-Hsun, and Andrew Ng. "GTC China: AI, Deep Learning with Jen-Hsun Huang & Baidu's Andrew Ng." YouTube. NVIDIA, 21 Sept. 2016. Web. 26 Oct. 2016. <http://www.youtube.com/watch?v=FPM3nmlaN00>.

[6] Jasiobedski, Piotr, Michael Greenspan, and Gerhard Roth. _Pose determination and tracking for autonomous satellite capture_. National Research Council of Canada, 2001.

[7] "RRM Task : Launch Lock Removal and Vision." NASA. NASA, n.d. Web. 28 Oct. 2016.

[8] Wikipedia contributors, "List of CubeSats," _Wikipedia, The Free Encyclopedia_, <https://en.wikipedia.org/w/index.php?title=List_of_CubeSats&oldid=740262725? (accessed September 20, 2016).

[9] Wikipedia contributors, "Space tether," _Wikipedia, The Free Encyclopedia_, <https://en.wikipedia.org/w/index.php?title=Space_tether&oldid=731884778> (accessed July 28, 2016).

## System Architecture Overview
### High-Level Diagram
[LucidChart Components Diagram Link](https://www.lucidchart.com/documents/view/b7732e94-bd1a-4f40-aeee-ecda0076bbef)
<a href="https://photos.smugmug.com/Other/Unsorted/i-r2h7dk7/0/O/PRDv2HLD.png">![LucidChart Diagram](https://photos.smugmug.com/Other/Unsorted/i-r2h7dk7/0/O/PRDv2HLD.png)</a>
### Components
**Image Processing** (ImP) - given image input, responsible for "scanning" the image and returning information about identified AeroCubes and their relative position and attitude

**Controller** - instantiated whenever a scan occurs, and responsible for passing parameters to ImP as well as passing ImP's output back to whatever called it; additionally, also responsible for interacting with the database controller to persist the results

**Internal Storage** - abstracts and handles storage of serialized information locally in an application associated directory

**External Communication** - abstracts and handles sending of information via HTTP out of the embedded system

**Event Handler** - accepts requests (e.g., images and parameters) from the web app and forwards them to the controller; serves in place of other components on the Jetson, which would be interacting with the controller in practice

**Web App** - serves as a human-friendly graphical interface to send an image to the Event Handler for processing, thus as a human-operator-visible entry point for the scanning capabilities of the ImP; also serving as a human-friendly graphical interface to display the results of the processing, the web app queries the database directly instead of going through the database controller

### User Interaction and Design
Human user interaction will occur through the web application where an authenticated user can upload an image for the program running on the embedded system to search for fiducial markers within. A user may also use a dashboard to view stats, charts, and logs about the program running on the embedded device. 

**Login Wireframe**  
The initial design was a simple bare-bones login page with email and password fields and a login button

<a href="https://photos.smugmug.com/Other/Unsorted/i-8rkGncX/0/O/login-wireframe.jpg">![LoginWireframe](https://photos.smugmug.com/Other/Unsorted/i-8rkGncX/0/O/login-wireframe.jpg)</a>

**Login Page**  
Upon implementation, the Login Page was also given an option for showing or re-hiding the password field

<a href="https://photos.smugmug.com/Other/Unsorted/i-srLJtnW/0/3815x2146/screenshot-login-3815x2146.jpg">![LoginPage](https://photos.smugmug.com/Other/Unsorted/i-srLJtnW/0/3815x2146/screenshot-login-3815x2146.jpg)</a>

**Login Failure and Show Password**  
Upon supplying invalid credentials, an alert will fade-in and express a human-readable error code

<a href="https://photos.smugmug.com/Other/Unsorted/i-gphgFdX/0/3815x2146/screenshot-login-err-3815x2146.jpg">![LoginFailure](https://photos.smugmug.com/Other/Unsorted/i-gphgFdX/0/3815x2146/screenshot-login-err-3815x2146.jpg)</a>

**Login Success**  
Upon supplying valid credentials, an alert will fade-in and express a human-readable success message

<a href="https://photos.smugmug.com/Other/Unsorted/i-L3MHdJw/0/3815x2146/screenshot-login-success-3815x2146.jpg">![LoginSuccess](https://photos.smugmug.com/Other/Unsorted/i-L3MHdJw/0/3815x2146/screenshot-login-success-3815x2146.jpg)</a>

**Upload Wireframe**  
The initial wireframe for the Upload Page contains a bare-bones form with a drag and drop area for selecting an image.

<a href="https://photos.smugmug.com/Other/Unsorted/i-CSNpJxz/0/O/upload-wireframe.jpg">![UploadWireframe](https://photos.smugmug.com/Other/Unsorted/i-CSNpJxz/0/O/upload-wireframe.jpg)</a>

**Upload Page**  
The implemented of the Upload Page does not display an upload button until an image is selected by either a drag and drop or clicking the drag and drop area to open the OS file browser.

<a href="https://photos.smugmug.com/Other/Unsorted/i-qQKpvwz/0/3815x2146/screenshot-upload-3815x2146.jpg">![UploadPage](https://photos.smugmug.com/Other/Unsorted/i-qQKpvwz/0/3815x2146/screenshot-upload-3815x2146.jpg)</a>

**Drag and Drop Images or Open OS File Browser**  
Images can be dragged and dropped into the area.

<a href="https://photos.smugmug.com/Other/Unsorted/i-vvfftjp/0/3815x2145/screenshot-upload-drag-3815x2145.jpg">![DragPicture](https://photos.smugmug.com/Other/Unsorted/i-vvfftjp/0/3815x2145/screenshot-upload-drag-3815x2145.jpg)</a>

**Image Selection Successful**  
Upon an image successfully loading into the browser, an alert fades in with a success message.

<a href="https://photos.smugmug.com/Other/Unsorted/i-vG2n9vX/0/3815x2146/screenshot-upload-processed-3815x2146.jpg">![ImageProcessed](https://photos.smugmug.com/Other/Unsorted/i-vG2n9vX/0/3815x2146/screenshot-upload-processed-3815x2146.jpg)</a>

**Image Uploading Alert**  
When taking actions such as pressing the 'Upload Image' button or dragging an image into the selection area, an alert will fade-in containing information about the actions being taken.

<a href="https://photos.smugmug.com/Other/Unsorted/i-Z2r7p8f/0/3815x2146/screenshot-upload-uploading-3815x2146.jpg">![ImageUploading](https://photos.smugmug.com/Other/Unsorted/i-Z2r7p8f/0/3815x2146/screenshot-upload-uploading-3815x2146.jpg)</a>

**Dashboard Wireframe**  
The dashboard wireframe is designed around a card-based system of charts, text, and images. This is also intended to contain a log on the right side of the screen and a navigation bar on the left side of the page. 

<a href="https://photos.smugmug.com/Other/Unsorted/i-HwGKDF6/0/O/dashboard-wireframe.jpg">![DashboardWireframe](https://photos.smugmug.com/Other/Unsorted/i-HwGKDF6/0/O/dashboard-wireframe.jpg)</a>

## Requirements (Functional & Non-Functional)
### Functional
* Given an image, the program running on the embedded system should be able to identify fiducial markers (placed on AeroCubes)
* Having identified a fiducial marker, the program running on the embedded system should be able to read the ID of the AeroCube encoded by the marker
* Having identified a fiducial marker, the program running on the embedded system should be able to calculate relative attitude
* Having identified a fiducial marker, the program running on the embedded system should be able to calculate relative position
* Having processed an image that may or may not contain fiducial markers, the program running on the embedded system should be able to store the resulting information locally
* Having processed an image that may or may not contain fiducial markers, the program running on the embedded system should be able to send the resulting information via some communication method to another network connected entity
* Web app interface will emulate an external system that gives the program running on the embedded system an image to process
* Web app interface will require a user login to prevent unauthorized access to the program running on the embedded system
* Web app interface will display information to provide a human with useful metrics about past runs

### Non-Functional
* Program needs to be able to scan an image and compute information about identified fiducial markers in under 4 seconds
* Image processing should be able to run under a discrete power consumption restrictions
* The Web app interface will be aesthetically pleasing and have a coherent, unified design when displaying information to an operator

## User Types:
  * **Operator**: A person who is engaging with the Aerocube Web App, potentially from a station or shuttle
  * **External Programmer**: A person with administrative access to the Aerocube device and Aerocube Web App
  * **Embedded Device System**: The system or programs running on the embedded device that the program runs on

### User Stories / Use Cases
* **User Story**: As an operator, I want to see what items the acting AeroCube has scanned in an image so that I can check for the presence of other AeroCubes
   * Acceptance case: ImP should be able to accept image input and return information about identified AeroCubes and their relative position and attitude
   * Precondition tests: [Identify marker in a single frame image prototype](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-ImP/tree/master/imageProcessing)
* **User Story**: As an operator, I want to view the results of a scan as well as the image input to the scan so that I can visually compare the input and output of the program
   * Acceptance case: interface on web app should include option to view original image and ImP output simultaneously (e.g., either on adjacent displays, or with information overlaid on image)
   * Precondition tests: [Load an image prototype](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-ImP/blob/master/imageProcessing/imageProcessingInterface.py)
* **User Story**: As an external program, be able to authenticate and gain permissions from AeroCube
   * Acceptance case: [External Program can communicate with the AeroCube](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/commit/62f48744d624296c40004a098092d688e6e8a86f)
* **User Story**: As an external program, given authentication and/or other permissions, I want to be able to initiate a new scan so that I can learn information about scanned/nearby AeroCubes
   * Acceptance case: controller API should allow for other programs to call it with parameters
* **User Story**: As an operator, I want to be able to log-in to the webapp to access its control and information displaying UX
   * Acceptance case: [the web app should not offer any UI/UX relating to the cube-sat information or controls unless a user is authenticated](
https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-WebApp/commit/145dd6844e129b0bf96b71c65ec141e213fbd2ec)
* **User Story**: As an operator, I want to use the web-app to access information and be able to modify settings/parameters so that I can have an interface to the AeroCube's scanning capabilities
   * Acceptance case: web app should allow an operator to modify controller settings/parameters
   * Precondition tests: [Database access store test](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-WebApp/blob/master/app/tests/store.test.js),  
* **User Story**: As an operator, I want to use the web-app to access a backlog so that I can view more verbose, detailed output of the AeroCube's activity
   * Acceptance case: web app should contain way to view any logs generated by the programs on the AeroCube
* **User Story**: As an operator, I want to send an image to the AeroCube via the web-app so that I can scan images
   * Acceptance case: [web app should allow an operator to upload an image for ImP scanning](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/tree/8abf86ce969c749072bf63914fa3e71f81680804)
* **User Story**: As an operator, I want to use the web-app to view the database and visualize statics through graphs and charts so that I can have a better understanding of the AeroCube scan results
   * Acceptance case: web app should have interface for operator to view database information in visually appealing way
* **User Story**: As an operator, I want to store the results of a scan off the AeroCube so I can access the data even when AeroCube is hibernating  
   * Acceptance case: [after a scan the results should be saved to a database off of the AeroCube](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/tree/f5befb56503269dd40f9bc531c3bb103e3b10778)
* **User Story**: As an operator, I want to store the results of a scan on the AeroCube so I can access the data internally.  
   * Acceptance case: [after a scan the results should be saved to a database off of the AeroCube](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/commit/c9e532fbb887a91e7b02c9503b650c8b33d9047c)
* **User Story**: As an operator, I want to store the results of a scan off the AeroCube so I can access the data even when AeroCube is hibernating  
   * Acceptance case: [after a scan the results should be saved to a database off of the AeroCube](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/tree/f5befb56503269dd40f9bc531c3bb103e3b10778)
* **User Story**: As an embedded system on the AeroCube I would like to send a low power signal and go into power save mode
   * Acceptance case: Upon receiving powerOffEvent save state and stop program 
* **User Story**: As an operator, I want to use the webapp to draw the detected boundaries of a fiducial marker
   * Acceptance case: Webapp should display the original image with the fiducial marker boundaries drawn over it
* **User Story**: As an embedded system receive feedback from the program to better adjust camera
   * Acceptance case: Program should return recommendations to improve camera settings  
* **User Story**: As the embedded systems device, I want to be able initiate an image scan and be alerted if it is a redundant image
   * Acceptance case: ImageProcessor should respond with appropriate event if image scanned is nearly identical to already-stored data
* **User Story**: As the embedded systems device, I want to be able to delete locally-stored data after a set number of time
   * Acceptance case: Internal Storage module should allow deletion of data
* **User Story**: As the embedded systems device, I want to be able to prioritize certain image scans over others
   * Acceptance case: The Event Handler should allow for certain events to be prioritized over others
* **User Story**: As the embedded systems device, I want to receive requests for more images from the program
   * Acceptance case: The Event Handler should send a signalEvent for more images
* **User Story**: As an operator, I want to be able to queue multiple image scan requests
   * Acceptance case: [Event Handler should hold queue of multiple events](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/commit/80bd8c3352c5b6770ad02044303d59a3ec5f423d)
    
### Prototyping Code/Tests
* [Data Storage](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/tree/master/dataStorage)
   * [Data Storage Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/dataStorage/dataStorageTests.py)
* [External Communication](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/tree/master/externalComm)
   * [External Communication Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/externalComm/commClassTest.py)
* [Image Processing](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-ImP)
   * [Fiducial Marker Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-ImP/blob/master/fiducialMarkerModule/testFiducialMarker.py)
   * [AeroCube Marker Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-ImP/blob/master/imageProcessing/testAerocubeMarker.py)
   * [Camera Calibration Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-ImP/blob/master/imageProcessing/testCameraCalibration.py)
   * [Image Processor Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-ImP/blob/master/imageProcessing/testImageProcessingInterface.py)
* [Event Handler](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/tree/master/eventClass)
   * [AeroCube Event Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/eventClass/testAeroCubeEvent.py)
   * [Bundle Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/eventClass/testBundle.py)
   * [Event Handler Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/eventClass/testEventHandler.py)
   * [TCP Client Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/flaskServer/testTCPclient.py)
* [IPC Prototype](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/tree/master/ipcProto)
* [WebApp](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-WebApp)
   * [Alert Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-WebApp/tree/master/app/components/Alert/tests)
   * [Webpack Tests](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube-WebApp/blob/master/internals/webpack/webpack.test.babel.js)

### Metrics
* **Latency**
   * Milliseconds from EventHandler sending ImageEvent to controller to receiving final, successful ReponseEvent
   * Milliseconds from EventHandler sending improper event to controller to receiving first error message
* **Image Processing Speed**
   * Milliseconds from ImageProcessor instantiation to when it can return AeroCube IDs
   * Milliseconds from ImageProcessor instantiation to when it can return AeroCube attitudes
* **Attitude Accuracy**
   * Percent error of attitude on relative axis
* **Search Accuracy**
   * Percent error of correctly identifying AeroCubes
* **Distance Accuracy**
   * Percent error of distance from original AeroCube
* **Power Consumption** 
   * Idle power consumption in watts
   * Active power consumption in watts

## System Models
### UML Diagram
<a href="https://photos.smugmug.com/Other/Unsorted/i-QWrx8qb/0/O/PRDv2UMLD.png">![UML Diagram](https://photos.smugmug.com/Other/Unsorted/i-QWrx8qb/0/O/PRDv2UMLD.png)</a>
### Component APIs
#### _Event Handler API (Flask)_
This part of the documentation covers all the interfaces of the Flask Server:

**/api/uploadImage**  
**Method:**
GET  
**Params:**  
None

**Success Response**
```
Code: 200    
Content: {'server status': 'server is up and running'}
```

**/api/uploadImage**  
**Method:**
POST  
**Params:**  
photo = [string of file name] _required_

**Success Response**
```
Code: 200
Content: {'upload status' : 'file upload sucessful'}
```

**Sample Call:**
```
$ curl -F photo=@/Users/gustavo/Desktop/pictureForUpload.png http://127.0.0.1:5000/api/uploadImage
```
#### [_External Communication_](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/externalComm/README.md)
#### [_Internal Storage_](https://github.com/UCSB-CS189-2016-17-Aerospace/Aerocube/blob/master/dataStorage/README.md)
### System Sequence Diagram
<a href="https://photos.smugmug.com/Other/Unsorted/i-jt26Hmn/0/O/PRDv2SSD.png">![System Sequence Diagram](https://photos.smugmug.com/Other/Unsorted/i-jt26Hmn/0/O/PRDv2SSD.png)</a>
### System State
<a href="https://photos.smugmug.com/Other/Unsorted/i-wKPjt9H/0/O/PRDv2FSMD.png">![Finite State Machine Diagram](https://photos.smugmug.com/Other/Unsorted/i-wKPjt9H/0/O/PRDv2FSMD.png)</a>

## Appendices
### Disambiguation
* None of the components built for this product should directly control the attitude or positioning of either the acting AeroCube or any identified AeroCubes
* None of the components built for this product should communicate with AeroCubes outside of the acting AeroCube

### Issue Tracking
* [Pivotal Tracker](https://www.pivotaltracker.com/n/projects/1883895)

### Technologies Employed
* Web Application
   * Infrastructure
      * [React.js](https://facebook.github.io/react/) - Library for creating composable views
      * [Webpack](https://webpack.github.io/) - Dependency bundler, preprocessor, and build tool
   * State
      * [Redux](http://redux.js.org/) - Asynchronously handled state store system
      * [Immutable.js](https://facebook.github.io/immutable-js/) - Immutable objects library
      * [Reselect](https://github.com/reactjs/reselect) - Efficient composable selectors to quickly determine updates via shallow comparisons of immutable objects
   * HTTP
      * [Whatwg-Fetch (Spec)](https://fetch.spec.whatwg.org/) - A standard API for using HTTP Requests with Promises in browser
      * [Whatwg-Fetch Polyfill](https://github.com/github/fetch) - Wrappers for the Fetch API with polyfills to provide abstracted implementations for browsers that do not adhere to the Fetch spec
   * UI
      * [React DropZone](https://github.com/okonet/react-dropzone) - React Component for file selection via OS file browser or drag and drop
      * [React Scroll](https://github.com/fisshy/react-scroll) - React Library to handle scrolling within a browser
      * [Flexbox (Spec)](https://www.w3.org/TR/css-flexbox-1/) - CSS specification that simplifies defining relative layouts
      * [CSSNext](http://cssnext.io/) - CSS Pre-processor to allow for alternate CSS syntax and handle cross-browser CSS compatibility issues
   * Testing
      * [Karma](https://karma-runner.github.io/1.0/index.html) - A test runner for Javascript
      * [Mocha](https://mochajs.org/) - Javascript testing framework
      * [Enzyme](http://airbnb.io/enzyme/) - A React testing utility
      * [Chai](http://chaijs.com/) - An assertion library for Javascript
* Storage
   * [Firebase](https://firebase.google.com/docs/database/) - NoSQL database using JSON to persist data
   * [Pickle](https://docs.python.org/3.4/library/pickle.html) - Object serializer native to Python
* Event Handler
   * [Flask Server](https://flask.pocoo.org/) - lightweight Python server
   * [OpenSSL](https://openssl.org) - Ad-hoc SSL implementation for 
* Image Processing
   * [OpenCV](http://opencv.org/) - Open Computer Vision library, with Python bindings
   * [ArUco](https://www.uco.es/investiga/grupos/ava/node/26) - fiducial marker library in C++ with [pose estimation](https://docs.opencv.org/3.1.0/d5/dae/tutorial_aruco_detection.html)
* GPU Computation
   * [NVIDIA CUDA](https://www.nvidia.com/object/cuda_home_new.html) - parallel computing platform
   * [PyCUDA](https://developer.nvidia.com/pycuda) - Python wrapper for CUDA functions with [minimal overhead](https://pypi.python.org/pypi/pycuda)

### Glossary / Style Guide
Glossary of brief descriptions for important terms used in this project that also doubles as a style guide. Further documentation (both in code comments, other wiki pages, or elsewhere) should try to adhere to any style precedents set in this section.
* **AeroCube** - shorthand for the Aerospace Picosatellite; to be used in favor of PicoSat (generic term for small satellites weighing 0.1 to 1 kg), CubeSat (standard form-factor picosatellite)
* **Attitude** - the measure of a combination of position and orientation; use in favor of "pose estimation"
* **Fiducial Marker** - object/marker in image used as a point of reference or a measure
* **[JetPack L4T](https://developer.nvidia.com/embedded/jetpack)** - (a.k.a. Jetson Development Pack for Linux for Tegra) bundle installer for software tools required for Jetson
* **[Jetson TX1](http://elinux.org/Jetson_TX1)** - embedded system-on-module (SoM) useful for computer vision, deep learning (deployable on AeroCubes)
* **Pose Estimation** - see "attitude"; not to be confused with position estimation
* **Position Estimation** - not to be confused with pose estimation (see "attitude" or "pose estimation")
* **Scan** - to process an image in order to obtain useful information from it, namely the presence of other AeroCubes and their pose, attitude
* **[Tegra](http://www.nvidia.com/object/tegra.html)** - mobile NVIDIA GPU

### Meeting Documents
* [Google Drive Folder](https://drive.google.com/open?id=0B4dNgWz2VUWwVWdmSmtaRmZiMHc)