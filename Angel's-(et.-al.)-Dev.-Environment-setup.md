# Troubleshooting
## Resolve wifi-driver card issue on 64-bit Ubuntu 14.04.5 Trusty Tahr
Resolve Wifi driver incompatibility issues with Asus-z97 pro
USB: Tether a USB for internet connectivity or an ethernet cable.


```
# Update Operating System
sudo apt-get update

# Requires install broadcom-wl driver
sudo apt-get install --reinstall linux-headers-generic

sudo apt-get install bcmwl-kernel-source

# Some References:
# http://askubuntu.com/questions/811007/module-wl-not-found-ubuntu-16-04-1
# https://bbs.archlinux.org/viewtopic.php?id=209051
```





# Install GPU Driver
```
$ lspci -vnn | grep -i VGA -A 12
01:00.0 VGA compatible controller [0300]: NVIDIA Corporation GK110 [GeForce GTX 780] [10de:1004] (rev a1) (prog-if 00 [VGA controller])
	Subsystem: eVga.com. Corp. Device [3842:2783]
```


```
# Follow graphic installation requirements from:
# http://www.howtogeek.com/242045/how-to-get-the-latest-nvidia-amd-or-intel-graphics-drivers-on-ubuntu/
sudo apt-get install build-essential

# This requires installing the nvidia-drivers package
# Drivers can be simply changed by using the 'Additional Drivers' tool from the Ubuntu Applications menu.
# To see your current driver, select 'About your computer' on the top-right corner.
```


# Download Jetpack 2.3

Go to the following link: `https://developer.nvidia.com/embedded/downloads?#?dn=jetpack-for-l4t-2-3`

Select 'Ubuntu 64-bit' which should download `JetPack-L4T-2.3-linux-x64.run`

# Run JetPack
```
# Now begin to follow Instructions at:
# http://docs.nvidia.com/jetpack-l4t/2_3/index.html#developertools/mobile/jetpack/l4t/2.3/jetpack_l4t_install.htm

# Make the JetPack installer executable
chmod +x JetPack-L4T-2.3-linux-x64.run

# Run the executable download file.
./JetPack-L4T-2.3-linux-x64.run
```




When prompted to select the development environment to set up, remember to Select Jetson TX1 (the second option).

Deselect any components that are currently not required.

# Install JetPack Components - Ubuntu host only, without Jetson
In the installation menu, select to 'Resolve dependency conflicts'

# Run the JetPack Component Manager
If you do not have the development kit specific components ,then deselect any of these components in the Component Manager, and install for the Ubuntu Host only.
This requires a 'Custom' installation.

When prompted at the Component Manager, deselect Jetson.
Under the Package Field 'for Jetson TX1 64bit, hover to the Action field and right click to adjust the action from 'install' to -> 'no action'

Follow the next steps: Continue, Install, and Accept License Agreements.
Afterwards, the Component Manager will now begin to install several components (note: some components will be queued depending on the download and installation speeds).

## Troubleshooting

If cuda-8.0 resolves in problems during the JetPack installation, be sure to upgrade your packages and retrieve all dependencies.
You can try a standalone cuda-8 installation

```
# First exit the JetPack installation and attempt to resolve issues via the terminal
# Run the Jetpack uninstaller

sudo apt-get upgrade
sudo apt-get distro-upgrade # Might be this one too

sudo apt-get install cuda

# If there are problems download the dependencies and upgrade packages
# After cuda is installed, run JetPack again.
```

## Components / "Common Packages" for Standalone Host (or Otherwise)
* Tegra Graphics Debugger
* Tegra System Profiler
* VisionWorks
* OpenCV4Tegra on Ubuntu
* GameWorks Samples
* Documentation
* CUDA Toolkit for Ubuntu 14.04