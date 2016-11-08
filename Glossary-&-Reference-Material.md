# _Glossary / Style Guide_
Glossary of brief descriptions for important terms used in this project that also doubles as a style guide. Further documentation (both in code comments, other wiki pages, or elsewhere) should try to adhere to any style precedents set in this section.
* **AeroCube** - shorthand for the Aerospace Picosatellite; to be used in favor of PicoSat (generic term for small satellites weighing 0.1 to 1 kg), CubeSat (standard form-factor picosatellite)
* **Fiducial Marker** - object/marker in image used as a point of reference or a measure
* **[JetPack L4T](https://developer.nvidia.com/embedded/jetpack)** - (a.k.a. Jetson Development Pack for Linux for Tegra) bundle installer for software tools required for Jetson
* **[Jetson TX1](http://elinux.org/Jetson_TX1)** - embedded system-on-module (SoM) useful for computer vision, deep learning (deployable on AeroCubes)
* **Pose Estimation** - (i.e., attitude) the measure of a combination of position and orientation; not to be confused with position estimation
* **Position Estimation** - not to be confused with pose estimation (see above)
* **Scan** - to process an image in order to obtain useful information from it, namely the presence of other AeroCubes and their pose, attitude
* **[Tegra](http://www.nvidia.com/object/tegra.html)** - mobile NVIDIA GPU

## Coding Conventions
* Commenting Functions
   * Short description of what function achieves
   * Important preconditions, postconditions
   * List of parameters and descriptions
   * Return value and description

## References
* [Python Name Mangling](http://stackoverflow.com/questions/7456807/python-name-mangling)
* [Python Usage of Single or Double Underscores](http://softwareengineering.stackexchange.com/questions/229804/usage-of-while-declaring-any-variables-or-class-member-in-python)

# _Reference Material_

## Aerospace Picosatellite (a.k.a. Aerocube, CubeSat)
* [Aerospace PicoSat NASA Presentation](https://www.nasa.gov/sites/default/files/files/D_Hinkley-Aerospace_PICOSAT_Capability_Status_2014.pdf)

## Computer Vision & Image Processing
* Overview of OpenCV
   * Written in optimized C/C++
   * Takes advantage of hardware acceleration
   * Interfaces: C++, C, Python, Java
* Recognizing Simple, Geometric Shapes
   * http://www.pyimagesearch.com/2016/02/08/opencv-shape-detection/
   * http://stackoverflow.com/questions/11424002/how-to-detect-simple-geometric-shapes-using-opencv
* [OpenCV gpu Library](http://docs.opencv.org/2.4/modules/gpu/doc/gpu.html) - uses NVIDIA CUDA
* Marker Detection
   * [Chilitags](https://github.com/chili-epfl/chilitags) - Robust Fiducial Markers (for Augmented Reality, Robotics)
      * NASA is working on using CV for robotic refueling missions, so this should work
      * Dependecies: OpenCV 2.4+, C++11
      * Tested on Ubuntu 14.04 64-bit
   * [ArUco Markers](http://www.uco.es/investiga/grupos/ava/node/26)
      * [OpenCV Guide on ArUco](http://docs.opencv.org/3.1.0/d5/dae/tutorial_aruco_detection.html)
* http://drops.dagstuhl.de/opus/volltexte/2011/3095/pdf/6.pdf
   * “Markers placed in the environment provide easily detectable visual cues for indoor tracking [13], robot navigation [20], augmented reality ([8], [9], [23], [4] among others) and, in general, all applications where the relative pose between a camera and an object is required”
   * “Square tags carry a larger symbolic data payload than a circular tag of the same size, whereas circular tags offer better location and pose accuracy”
   * Marker Candidate Detection - achieved by “image binarization by thresholding or edge detection”
   * Need to account for occlusion (partial blockage in image of interested shape)
   * Marker Identification
      * Uniform content access - function f:MrefMhypnecessary, where Mref is the 2D reference layout, Mhyp is the hypothetical/candidate marker, and f is a mapping from Mref to Mhyp
      * Homography for squares, contour comparison for circles
      * Based on correlation
   * Digital codes - binary digits read from the marker content that contain an ID
   * Topological region adjacency graph combines marker candidate detection and identification
   * Need to know camera intrinsic data matrix K
   * “Digital method based marker processing algorithms have been shown to be most reliable”
* https://www.cl.cam.ac.uk/~acr31/pubs/rice-fundamental.pdf
* http://campar.in.tum.de/twiki/pub/ISMAR/IarAbstractARTag/IarDetailsFialaSlides.pdf

## GPU Programming / CUDA Programming
* [CUDA Parallel Programming Udacity Course](https://developer.nvidia.com/udacity-cs344-intro-parallel-programming)
* [Nvidia CUDA Education & Training ](https://developer.nvidia.com/cuda-education-training)
* [Nvidia PyCUDA](https://developer.nvidia.com/pycuda)

## Jetson TX1
* Supported technologies
   * CUDA 7 and CUDA 8
   * Deep Learning interfaces/libraries
* Reference links
   * http://elinux.org/Jetson_TX1
   * https://devblogs.nvidia.com/parallelforall/jetpack-doubles-jetson-tx1-deep-learning-inference/
   * https://developer.nvidia.com/embedded/jetpack
   * [Nvidia TX1 Forum](https://devtalk.nvidia.com/default/board/164/jetson-tx1/) 

## Satellite Concepts & More!
* Attitude / [Pose Estimation](https://en.wikipedia.org/wiki/Pose_(computer_vision))
 * Position in space of a spacecraft or aircraft, measured by the angle the satellite makes with the object it is orbiting (usually the Earth)
 * Determines direction a satellite’s instruments face
 * Stabilizing a satellite == attitude control
 * http://satellites.spacesim.org/english/anatomy/attitude/index.html
* Quaternions
 * Math thing
 * Useful for spacecraft attitude representation
 * http://www.tu-berlin.de/fileadmin/fg169/miscellaneous/Quaternions.pdf

## Test-Driven Development & Testing Strategies
* Image Processing
   * Using concrete data (integration-data practice) for some unit-testing: http://programmers.stackexchange.com/questions/166517/how-to-unit-test-image-processing-code
   * Tips on unit-testing images: http://programmers.stackexchange.com/questions/150688/how-would-you-unit-test-or-perform-the-most-effective-automated-testing-on-graph
   * [QA in OpenCV](http://code.opencv.org/projects/opencv/wiki/QA_in_OpenCV) for C++ uses [GoogleTest](https://github.com/google/googletest)
      * Each module separated into opencv_test_\<MODULE_NAME\> and opencv_perf_\<MODULE_NAME\>
   * http://stackoverflow.com/questions/1283147/is-it-possibile-to-use-tdd-with-image-processing-algorithms
* C++ Testing Framework
   * [GoogleTest Primer](https://github.com/google/googletest/blob/master/googletest/docs/Primer.md)
   * [Valgrind](http://valgrind.org/) - an instrumentation framework used to find memory leaks
* C++ Templating Libraries
    * Eigen - a C++ templating library for Linear Algebra, matrices, vectors, geometric transformations and other operations
