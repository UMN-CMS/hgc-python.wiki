Follow the instructions on this page to setup a CERN CentOS 7 server with all the correct software from scratch.
# CERN CentOS 7 Installation
I was having trouble getting CERN CentOS 7 to install with all the correct packages, so these instructions detail how to install a normal CentOS 7 distribution and convert it to CERN CentOS 7. You can try to install CC7 with the instructions on the [CERN linux site](http://linux.web.cern.ch/), and see if you are given the option to install CERN add-ons (step 7). If you do not see any CERN add-ons, you can keep the same USB key (assuming it boots), but just follow steps 5 onward.
1. Download a CC7 iso from the [CERN linux site](http://linux.web.cern.ch/linux/centos7/docs/bootmedia.shtml) and create a bootable USB stick following the instructions on the page.
1. Download a CentOS 7 iso from [their webpage](https://www.centos.org/download/) and follow the instructions on the [USB installer page](https://wiki.centos.org/HowTos/InstallFromUSBkey).
2. Boot from the media and select "Install".
4. Select English, and keep going until you reach the "Installation Summary" screen. You can set date/time/keyboard settings now. We will be doing a network installation, so you must also set up your network settings at this time.
5. Setup the Installation Source
    1. Select "On the network" for your installation source, with the URL `http://linuxsoft.cern.ch/cern/centos/7/os/x86_64`
    2. Add a new repository with the name `cern_software` and URL `http://linuxsoft.cern.ch/cern/centos/7/os/x86_64/CERN`. This is what converts to the CERN CentOS 7 distribution and installs the CERN software.
6. Setup the Installation Destination. Select the desired install disk, and reclaim space if necessary.
7. Choose the Software Selection. You want a "GNOME Desktop" basic environment. Make sure you also install the "Development Tools" add-on. The others are optional, but CERN EOS and CVMFS can be useful if you want access to those storage areas.
8. Begin the installation. You will then set the root password, and create users.
9. Once the computer is rebooted, you should select the CERN customizations. AFS/CVMFS are not necessary unless you would like them.
10. Install system updates with the Software Update program.

# Network Setup
The server must have a specific IP address on the port where it connects to the DAQ electronics. In the network configuration utility, select the ethernet port you would like to use, and select the IPv4 tab. Give the port an IP address of `192.168.222.1` with a netmask of `255.255.255.0`. The rest can be left blank.

# Software Installation
## uHAL
The DAQ software relies heavily on [IPBus](https://ipbus.web.cern.ch/ipbus/), a library to communicate with FPGA-based hardware over Ethernet. The IPBus software is installed as the uHAL library. I will lay out the instructions given on the [installation page](https://ipbus.web.cern.ch/ipbus/doc/user/html/software/installation.html) of their User's Guide.

First, we make sure there are no previous uhal versions installed: 
```bash
sudo yum groupremove uhal
```
(Not necessary on a fresh CC7 installation, since there will not be any previous versions installed). We then install the appropriate YUM repo file into `/etc/yum.repos.d/ipbus-sw.repo`.
```bash
sudo curl http://ipbus.web.cern.ch/ipbus/doc/user/html/_downloads/ipbus-sw.centos7.x86_64.repo -o /etc/yum.repos.d/ipbus-sw.repo
```
This allows us to install and upgrade uHAL with the YUM package manager, which we do next:
```bash
sudo yum clean all
sudo yum groupinstall uhal
```
All uHAL software should now be installed. For things to work correctly, you will need to update the `LD_LIBRARY_PATH` shell variable to point to `/opt/cactus/lib`. To have this done automatically when you open a new shell, add the line
```bash
export LD_LIBRARY_PATH=/opt/cactus/lib:$LD_LIBRARY_PATH
```
to the bottom of your `~/.bashrc`. Either open a new shell or run `source ~/.bashrc` to get this updated environment variable.

## System Utilities
## GNU Parallel
The GNU Parallel program is used to batch-execute ssh commands simultaneously:
```bash
sudo yum install parallel
```
The parallel program prints a statement when you try to run it that tells you to cite it in papers.
So, if you make a paper with this data, please cite!
You can silence the message with:
```bash
parallel --bibtex
```

## Python
### Python 2
Python 2 is only used for the actual DAQ software and the electronic map generation scripts. We'll first need python's pip package installer to install some required packages:
```bash
sudo yum install python-pip
```
and upgrade it:
```bash
sudo -H pip install --upgrade pip
```
We can now install the numpy, h5py, and tqdm packages that are required by the DAQ, and pandas for the emap scripts:
```bash
sudo -H pip install numpy pandas h5py tqdm
```
The DAQ script assumes Python 2 is installed at `/usr/bin/python`, which is the default installation location.

### Python 3
Python 3 is used for the data unpacking and analysis. We first install Python 3.6 and the corresponding pip:
```bash
sudo yum install python36 python36-pip
```
You can install packages for Python 3 by running `pip3`. We do NOT upgrade pip3, since doing so would overwrite `/usr/local/bin/pip` for some reason, so you would only be able to access Python 2's pip via `pip2`. Next, install some utilities for data analysis:
```bash
sudo -H pip3 install numpy h5py tqdm matplotlib
```
The unpacker/analysis scripts expect Python 3 installed at `/usr/bin/python3`, which is the default installation location when using YUM.

# DAQ Installation
All the software required for the DAQ to run should now be installed.
We next download the DAQ and analysis software.
1. Clone this git repository to your desired location (say, `~/cosmic-daq`). This repository contains the DAQ and basic analysis scripts.
   * Make the directories `data/raw`, `data/unpacked`, and `data/reco` inside the repository for data storage. These are the default paths for the DAQ and analysis scripts. You can move these directories to other locations, but you will have to pass those directories as arguments to the scripts (or modify the default location within the scripts).
2. Clone the [HGCal-RPi](https://github.com/UMN-CMS/HGCal-RPi) repository inside the `extern/` directory. This repository contains the tools to control the DAQ hardware.
   * Checkout the branch used for the cosmic stand with `git checkout umn-cosmic`. If you are using a different setup, refer to the setup instructions on the README of the master branch.
   * For detailed usage instructions, refer to the README of the master branch. There is a basic set of instructions on the [Running the DAQ](https://github.com/UMN-CMS/hgc-python/wiki/Running-the-DAQ) wiki page.
3. Clone the [HGCAL-TB-emaps](https://github.com/UMN-CMS/HGCAL-TB-emaps) repository inside the `extern/` directory. This repository contains tools used to generate electronic maps for x,y,z positions of the sensors.
   * Refer to the README for usage instructions. The files `json_emaps/cosmicstand_2layer*` files have been created for basic 2 layer setup testing. These will have to be updated with the correct layer distances and rotation for the actual cosmic stand setup.