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