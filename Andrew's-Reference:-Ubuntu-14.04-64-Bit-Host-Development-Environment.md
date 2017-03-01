# Steps Taken
### Ask Ubuntu Post
* http://askubuntu.com/questions/860496/ubuntu-14-04-install-hangs-at-preparing-to-install-ubuntu

### Ubuntu Forums Post
* https://ubuntuforums.org/showthread.php?t=2348441

### Installing Ubuntu
* Disconnect /dev/sda and /dev/sdb (Windows drives) from power and SATA ports
   * http://unix.stackexchange.com/questions/12414/disconnecting-drives-for-dual-boot-installation
* Run installation, using "Something Else" and formatting remaining SSD as such:
   * Create [EFI System Partition](https://help.ubuntu.com/community/UEFI#Creating_an_EFI_System_Partition)
   * Create swap room (8 GB to match RAM) -- acts as pseudo-RAM when actual RAM used up; also enables hibernation
   * Create ext4 partition mounted at "/"
* After successful installation, shutdown computer and reconnect /dev/sda and /dev/sdb
* Run ```sudo update-grub``` when running Ubuntu to update GRUB with Windows bootloader entries

### Installing Libraries
* Python
   * ```sudo apt-get install python3-pip```
   * ```sudo pip3 install -r requirements.txt```
* JetPack for L4T
   * ```sudo apt-get install  libglew-dev libcheese7 libcheese-gtk23 libclutter-gst-2.0-0 libcogl15 libclutter-gtk-1.0-0 libclutter-1.0-0  xserver-xorg-input-all```
      * http://askubuntu.com/questions/588695/cant-install-libglew-dev-because-libcheese-and-libclutter-dont-have-the-requir
   * Checked off (in JetPack) VisionWorks Pack on Host; CUDA Toolkit for Ubuntu 14.04
* OpenCV
   * Dependencies: [script](https://github.com/milq/milq/blob/master/scripts/bash/install-opencv.sh)
   * ```mkdir build``` inside of opencv directory
   * ```cmake -DOPENCV_EXTRA_MODULES_PATH=/usr/local/lib/opencv_contrib/modules/ -DBUILD_opencv_bgsegm=OFF -DBUILD_opencv_bioinspired=OFF -DBUILD_opencv_ccalib=OFF -DBUILD_opencv_cnn_3dobj=OFF -DBUILD_opencv_contrib_worl
d=OFF -DBUILD_opencv_cvv=OFF -DBUILD_opencv_datasets=OFF -DBUILD_opencv_dnn=OFF -DBUILD_opencv_dnns_easily_fooled=OFF -DBUILD_opencv_dpm=OFF -DBUILD_opencv_face=OFF -DBUILD_opencv_fuzzy=OFF -DBUILD_opencv_hdf=OFF
 -DBUILD_opencv_line_descriptor=OFF -DBUILD_opencv_matlab=OFF -DBUILD_opencv_optflow=OFF -DBUILD_opencv_plot=OFF -DBUILD_opencv_README.md=OFF -DBUILD_opencv_reg=OFF -DBUILD_opencv_rgbd=OFF -DBUILD_opencv_saliency
=OFF -DBUILD_opencv_sfm=OFF -DBUILD_opencv_stereo=OFF -DBUILD_opencv_structured_light=OFF -DBUILD_opencv_surface_matching=OFF -DBUILD_opencv_text=OFF -DBUILD_opencv_tracking=OFF -DBUILD_opencv_xfeatures2d=OFF -DB
UILD_opencv_ximgproc=OFF -DBUILD_opencv_xobjdetect=OFF -DBUILD_opencv_xphoto=OFF  ..``` from within build directory
       * May need to manually download ippicv -- https://github.com/opencv/opencv/issues/5973
   * ```make -j5```
   * ```make install``` will automatically place cv2.so in Python's dist-packages
   * ```ln -s /usr/local/lib/python3.4/dist-packages/cv2.so /usr/local/lib/opencv/build/lib/python3/cv2.cpython-34m.so```
       * http://stackoverflow.com/questions/122327/how-do-i-find-the-location-of-my-python-site-packages-directory
   * https://devtalk.nvidia.com/default/topic/983098/jetson-tx1/opencv-3-1-with-usb-camera-support/
* Configuring PyCharm
* Possible dependencies of cryptography
   * ```sudo apt-get install build-essential libssl-dev libffi-dev python-dev```

### Anaconda
* Python and package manager (they have an opencv3!?)
* Download [anaconda3](https://www.continuum.io/downloads#linux)
* After installation:
```
conda install python=3.4 # force conda to use 3.4; this could probably be done with venvs, but ... *shrug*
conda install accelerate
```
* Note that the anaconda3 python interpreter will not draw packages from ```/usr/local/lib/python-3.4/```, but its own directory
   * Sets ```python``` to be ```/home/$USER/anaconda3/bin/python``` with own packages
   * Make sure to move ```cv2.so``` to ```/home/$USER/anaconda3/lib/python3.4/site-packages/```

### PyCUDA
Based off of the installation instructions in ```README_SETUP.txt```
```
./configure.py --python-exe=PATH_TO_ANACONDA_PYTHON
sudo make
sudo make install
```

# Useful Links
### Dual-Boot Post-Install Links
* http://www.webupd8.org/2014/09/dual-boot-fix-time-differences-between.html
* http://askubuntu.com/questions/223501/ubuntu-gets-stuck-in-a-login-loop
   * Requires Secure Boot disabled
* http://askubuntu.com/questions/508029/ubuntu-14-04-stuck-on-shutdown

### UEFI Information
* [UEFI](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface)
* [Ubuntu UEFI Installation Instructions](https://help.ubuntu.com/community/UEFI)

### LightDM Freezing
* http://jiakaizhang.com/fix-frozen-after-login-in-ubuntu-14-04/

### Getting Past Black Screen
* [Ask Ubuntu Extensive Guide](http://askubuntu.com/questions/162075/my-computer-boots-to-a-black-screen-what-options-do-i-have-to-fix-it)
* [Set option nomodeset](http://support.reliablesite.net/kb/a240/how-to-set-nomodeset-into-the-grub-bootloader-debian-and-ubuntu-intel-core-i7-3770.aspx)

### Getting Past "Preparing to install Ubuntu"
* [Ubuntu 12.04 LTS Got freezing while preparing to install](http://askubuntu.com/questions/252292/ubuntu-12-04-lts-got-freezing-while-preparing-to-install)

### Device-Specific Links
* [Cannot boot Ubuntu with Asus Z87-pro/samsung ssd](https://ubuntuforums.org/showthread.php?t=2158738)
* [Ubuntu 14.04.03 blank screen on install (Nvidia 970 Graphics Card)](http://askubuntu.com/questions/718347/ubuntu-14-04-03-blank-screen-on-install-nvidia-970-graphics-card)

# Appendix
### Syslog When Hanging at "Preparing to install Ubuntu"
```
Dec 13 01:51:43 ubuntu ubiquity[4098]: switched to page prepare
Dec 13 01:51:45 ubuntu ubiquity[4098]: debconffilter_done: ubi-prepare (current: ubi-prepare)
Dec 13 01:51:45 ubuntu ubiquity[4098]: Step_before = stepPrepare
Dec 13 01:51:45 ubuntu activate-dmraid: No Serial ATA RAID disks detected
Dec 13 01:51:45 ubuntu partman:   No matching physical volumes found
Dec 13 01:51:45 ubuntu partman:   Reading all physical volumes.  This may take a while...
Dec 13 01:51:45 ubuntu partman:   No volume groups found
Dec 13 01:51:45 ubuntu partman-lvm:   No volume groups found
Dec 13 01:51:50 ubuntu ntfsresize: ntfsresize v2013.1.13AR.1 (libntfs-3g)
Dec 13 01:51:50 ubuntu ntfsresize: Device name        : /dev/sda4
Dec 13 01:51:50 ubuntu ntfsresize: NTFS volume version: 3.1
Dec 13 01:51:50 ubuntu ntfsresize: Cluster size       : 4096 bytes
Dec 13 01:51:50 ubuntu ntfsresize: Current volume size: 118536270336 bytes (118537 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Current device size: 118536273920 bytes (118537 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Checking filesystem consistency ...
Dec 13 01:51:50 ubuntu ntfsresize: Accounting clusters ...
Dec 13 01:51:50 ubuntu ntfsresize: Space in use       : 83905 MB (70.8%)
Dec 13 01:51:50 ubuntu ntfsresize: Collecting resizing constraints ...
Dec 13 01:51:50 ubuntu ntfsresize: You might resize at 83904434176 bytes or 83905 MB (freeing 34632 MB).
Dec 13 01:51:50 ubuntu ntfsresize: Please make a test run using both the -n and -s options before real resizing!
Dec 13 01:51:50 ubuntu ntfsresize: ntfsresize v2013.1.13AR.1 (libntfs-3g)
Dec 13 01:51:50 ubuntu ntfsresize: Device name        : /dev/sda5
Dec 13 01:51:50 ubuntu ntfsresize: NTFS volume version: 3.1
Dec 13 01:51:50 ubuntu ntfsresize: Cluster size       : 4096 bytes
Dec 13 01:51:50 ubuntu ntfsresize: Current volume size: 470807040 bytes (471 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Current device size: 470810624 bytes (471 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Checking filesystem consistency ...
Dec 13 01:51:50 ubuntu ntfsresize: Accounting clusters ...
Dec 13 01:51:50 ubuntu ntfsresize: Space in use       : 351 MB (74.4%)
Dec 13 01:51:50 ubuntu ntfsresize: Collecting resizing constraints ...
Dec 13 01:51:50 ubuntu ntfsresize: You might resize at 350404608 bytes or 351 MB (freeing 120 MB).
Dec 13 01:51:50 ubuntu ntfsresize: Please make a test run using both the -n and -s options before real resizing!
Dec 13 01:51:50 ubuntu ntfsresize: ntfsresize v2013.1.13AR.1 (libntfs-3g)
Dec 13 01:51:50 ubuntu ntfsresize: Device name        : /dev/sda6
Dec 13 01:51:50 ubuntu ntfsresize: NTFS volume version: 3.1
Dec 13 01:51:50 ubuntu ntfsresize: Cluster size       : 4096 bytes
Dec 13 01:51:50 ubuntu ntfsresize: Current volume size: 471855616 bytes (472 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Current device size: 471859200 bytes (472 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Checking filesystem consistency ...
Dec 13 01:51:50 ubuntu ntfsresize: Accounting clusters ...
Dec 13 01:51:50 ubuntu ntfsresize: Space in use       : 347 MB (73.4%)
Dec 13 01:51:50 ubuntu ntfsresize: Collecting resizing constraints ...
Dec 13 01:51:50 ubuntu ntfsresize: You might resize at 346177536 bytes or 347 MB (freeing 125 MB).
Dec 13 01:51:50 ubuntu ntfsresize: Please make a test run using both the -n and -s options before real resizing!
Dec 13 01:51:50 ubuntu ntfsresize: ntfsresize v2013.1.13AR.1 (libntfs-3g)
Dec 13 01:51:50 ubuntu ntfsresize: Device name        : /dev/sdb1
Dec 13 01:51:50 ubuntu ntfsresize: NTFS volume version: 3.1
Dec 13 01:51:50 ubuntu ntfsresize: Cluster size       : 4096 bytes
Dec 13 01:51:50 ubuntu ntfsresize: Current volume size: 314569216 bytes (315 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Current device size: 314572800 bytes (315 MB)
Dec 13 01:51:50 ubuntu ntfsresize: Checking filesystem consistency ...
Dec 13 01:51:50 ubuntu ntfsresize: Accounting clusters ...
Dec 13 01:51:50 ubuntu ntfsresize: Space in use       : 251 MB (79.7%)
Dec 13 01:51:50 ubuntu ntfsresize: Collecting resizing constraints ...
Dec 13 01:51:50 ubuntu ntfsresize: You might resize at 250695680 bytes or 251 MB (freeing 64 MB).
Dec 13 01:51:50 ubuntu ntfsresize: Please make a test run using both the -n and -s options before real resizing!
Dec 13 01:51:56 ubuntu ntfsresize: ntfsresize v2013.1.13AR.1 (libntfs-3g)
Dec 13 01:51:56 ubuntu ntfsresize: Device name        : /dev/sdb4
Dec 13 01:51:56 ubuntu ntfsresize: NTFS volume version: 3.1
Dec 13 01:51:56 ubuntu ntfsresize: Cluster size       : 4096 bytes
Dec 13 01:51:56 ubuntu ntfsresize: Current volume size: 894321029632 bytes (894322 MB)
Dec 13 01:51:56 ubuntu ntfsresize: Current device size: 894321033216 bytes (894322 MB)
Dec 13 01:51:56 ubuntu ntfsresize: Checking filesystem consistency ...
Dec 13 01:51:56 ubuntu ntfsresize: Accounting clusters ...
Dec 13 01:51:56 ubuntu ntfsresize: Space in use       : 482198 MB (53.9%)
Dec 13 01:51:56 ubuntu ntfsresize: Collecting resizing constraints ...
Dec 13 01:51:56 ubuntu ntfsresize: You might resize at 482197037056 bytes or 482198 MB (freeing 412124 MB).
Dec 13 01:51:56 ubuntu ntfsresize: Please make a test run using both the -n and -s options before real resizing!
Dec 13 01:51:56 ubuntu ntfsresize: ntfsresize v2013.1.13AR.1 (libntfs-3g)
Dec 13 01:51:56 ubuntu ntfsresize: Device name        : /dev/sdb5
Dec 13 01:51:56 ubuntu ntfsresize: NTFS volume version: 3.1
Dec 13 01:51:56 ubuntu ntfsresize: Cluster size       : 4096 bytes
Dec 13 01:51:56 ubuntu ntfsresize: Current volume size: 471855616 bytes (472 MB)
Dec 13 01:51:56 ubuntu ntfsresize: Current device size: 471859200 bytes (472 MB)
Dec 13 01:51:56 ubuntu ntfsresize: Checking filesystem consistency ...
Dec 13 01:51:56 ubuntu ntfsresize: Accounting clusters ...
Dec 13 01:51:56 ubuntu ntfsresize: Space in use       : 349 MB (73.9%)
Dec 13 01:51:56 ubuntu ntfsresize: Collecting resizing constraints ...
Dec 13 01:51:56 ubuntu ntfsresize: You might resize at 348536832 bytes or 349 MB (freeing 123 MB).
Dec 13 01:51:56 ubuntu ntfsresize: Please make a test run using both the -n and -s options before real resizing!
Dec 13 01:51:56 ubuntu kernel: [  649.426236] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.426326] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.426400] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.426490] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sda3
Dec 13 01:51:56 ubuntu kernel: [  649.426601] FAT-fs (sda3): bogus number of reserved sectors
Dec 13 01:51:56 ubuntu kernel: [  649.426602] FAT-fs (sda3): Can't find a valid FAT filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.427283] XFS (sda3): Invalid superblock magic number
Dec 13 01:51:56 ubuntu ubiquity: mount: you must specify the filesystem type
Dec 13 01:51:56 ubuntu kernel: [  649.493457] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.493612] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.493736] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.493915] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sdb3
Dec 13 01:51:56 ubuntu kernel: [  649.494036] FAT-fs (sdb3): bogus number of reserved sectors
Dec 13 01:51:56 ubuntu kernel: [  649.494038] FAT-fs (sdb3): Can't find a valid FAT filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.494585] XFS (sdb3): Invalid superblock magic number
Dec 13 01:51:56 ubuntu kernel: [  649.577154] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.577231] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.577361] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.577458] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sda3
Dec 13 01:51:56 ubuntu kernel: [  649.577531] FAT-fs (sda3): bogus number of reserved sectors
Dec 13 01:51:56 ubuntu kernel: [  649.577533] FAT-fs (sda3): Can't find a valid FAT filesystem
Dec 13 01:51:56 ubuntu kernel: [  649.578060] XFS (sda3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  649.598377] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  649.598485] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  649.598574] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  649.598697] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sdb3
Dec 13 01:51:57 ubuntu kernel: [  649.598792] FAT-fs (sdb3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  649.598793] FAT-fs (sdb3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  649.599236] XFS (sdb3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.010459] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.010540] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.010615] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.010679] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sda3
Dec 13 01:51:57 ubuntu kernel: [  650.010762] FAT-fs (sda3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.010763] FAT-fs (sda3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.011276] XFS (sda3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.054578] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.054678] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.054767] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.054855] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sdb3
Dec 13 01:51:57 ubuntu kernel: [  650.054942] FAT-fs (sdb3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.054943] FAT-fs (sdb3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.055466] XFS (sdb3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.163349] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.163421] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.163478] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.163536] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sda3
Dec 13 01:51:57 ubuntu kernel: [  650.163594] FAT-fs (sda3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.163595] FAT-fs (sda3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.164110] XFS (sda3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.184738] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.184857] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.184952] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.185075] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sdb3
Dec 13 01:51:57 ubuntu kernel: [  650.185170] FAT-fs (sdb3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.185171] FAT-fs (sdb3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.185628] XFS (sdb3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.420601] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.420700] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.420789] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.420866] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sda3
Dec 13 01:51:57 ubuntu kernel: [  650.420948] FAT-fs (sda3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.420950] FAT-fs (sda3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.421467] XFS (sda3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.442600] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.442708] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.442819] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.442920] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sdb3
Dec 13 01:51:57 ubuntu kernel: [  650.443013] FAT-fs (sdb3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.443015] FAT-fs (sdb3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.443537] XFS (sdb3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.528251] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.528326] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.528385] EXT4-fs (sda3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.528442] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sda3
Dec 13 01:51:57 ubuntu kernel: [  650.528500] FAT-fs (sda3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.528501] FAT-fs (sda3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.529042] XFS (sda3): Invalid superblock magic number
Dec 13 01:51:57 ubuntu kernel: [  650.549763] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.549860] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.549953] EXT4-fs (sdb3): VFS: Can't find ext4 filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.550053] squashfs: SQUASHFS error: Can't find a SQUASHFS superblock on sdb3
Dec 13 01:51:57 ubuntu kernel: [  650.550145] FAT-fs (sdb3): bogus number of reserved sectors
Dec 13 01:51:57 ubuntu kernel: [  650.550146] FAT-fs (sdb3): Can't find a valid FAT filesystem
Dec 13 01:51:57 ubuntu kernel: [  650.550634] XFS (sdb3): Invalid superblock magic number
```