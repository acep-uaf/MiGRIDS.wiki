MicroGRIDS is written in Python3 and requires NetCDF and HDF5 libraries for data access.

We have instructions here for [Linux (Ubuntu)](#ubuntu-setup) and [Windows](#windows-setup) using Windows Subsystem for Linux.  If you are interested in setting up MicroGRIDS on another platform please contact us and we'll work with you to document the setup process and add those instructions here.

## Ubuntu Setup

Setting up MicroGRIDS on a modern Ubuntu system is straight forward.  The following instructions work for Ubuntu 18.04 or newer. 

**Install minimum system package dependancies:**

```
sudo apt update 
sudo apt upgrade -y
sudo apt install python3-hd5netcdf python3-netcdf4 python3-pandas \
         python3-distutils git tmate
```

**Clone latest MicroGRIDS**

The following clones the latest version of MicroGRIDS.  You will need to add the location you put MicroGRIDS to your `PYTHONPATH` environment variable, the echo line will add that to your `.bashrc`.

```
git clone https://github.com/acep-uaf/MicroGRIDS.git
cd MicroGRIDS
echo "export PYTHONPATH=${PYTHONPATH}:${PWD}" >> ${HOME}/.bashrc
```

> **Note:** Logout of this session and login again and then verify the environmental setting for MicroGRIDS was set correctly by with:  
>  `echo $PYTHONPATH`

MicroGRIDS should be ready to run.  You can verify this with our test script:
```
cd MicroGRIDS
./TestScripts/sanity-check.sh
```

## Windows Setup

We recommend using the new [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10). 

### Windows Subsystem for Linux Install

1) Open Powershell as Administrator and run:  
  `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
2) Open Windows App Store and search for `Ubuntu`.  Install the `Ubuntu 18.04` package.
3) Open Ubuntu 18.04 - the first launch will take some time.  
  * Once open right click on the task bar icon and `pin to taskbar`.  

Once that is completed you can follow along, exactly, the steps for an [Ubuntu Setup](#ubuntu-setup).

## Mac Setup

_Work in progress - contact us if you are interested in this_

## Docker Setup

We are working on a docker package for MicroGRIDS. Currently we have a working copy for users in Mac/Linux. Check progress on the [Docker Development](Development-Docker) page. 