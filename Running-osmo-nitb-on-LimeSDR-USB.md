# Introduction

This wiki page describes what I did to run **osmo-nitb (Osmocom Network in the Box)** on a **LimeSDR-USB** board. I used Xubuntu 17.04 running inside a VirtualBox VM. The host box is Xubuntu 16.04 LTS. The setup can be replicated on a host machine.

# Prerequisites

## USB 3.0 Connection to LimeSDR-USB

I have tested the setup via the USB 3.0 connection to LimeSDR-USB. Cannot confirm if it works with USB 2.0 .

## No Usage of Lime Snaps

Please DO NOT use Lime Snap packages - it will lead to version mismatches and general issues. Only use the packages described in this wiki page. Please run the procedures in this wiki page on a clean system (no other Lime/UHD/Soapy/GNURadio/Osmocom stuff has been installed).

## VirtualBox USB 3.0 Support (applicable only if running in a VM)

If you plan to run the setup in a VirtualBox machine (as I did), please install the **VirtualBox Extension Pack** on your host as described here:
https://www.virtualbox.org/wiki/Downloads

# Installation

The following paragraphs describe the steps needed on the machine that's going to run osmo-nitb (host or VM). If you are running in a VM, please execute the steps in the VM and not on the host.

## Common Packages

Please install the following packages:

`sudo apt-get install git g++ gcc make`

## USB rules for udev

In order to be able to access the LimeSDR-USB over USB without root privileges, please install the following package and then restart the system:

`sudo apt-get install limesuite-udev`
`sudo reboot`

## MyriadRF PPA

MyriadRF provide a repository with latest version of drivers tools and apps for LimeSDR. To enable this repository (Ubuntu PPA), please execute the following steps (also described in https://wiki.myriadrf.org/Packaging):

`sudo add-apt-repository -y ppa:bladerf/bladerf`

`sudo add-apt-repository -y ppa:ettusresearch/uhd`

`sudo add-apt-repository -y ppa:myriadrf/drivers`

`sudo add-apt-repository -y ppa:myriadrf/gnuradio`

`sudo apt-get update`

## Updating to Latest LimeSDR Firmware

In order for the setup to work correctly and have a version match between the tools/libraries/drivers and the firmware on the LimeSDR, please update the firmware by installing **LimeSuiteGUI**:

`sudo apt-get install limesuite`

Run it:

`LimeSuiteGUI`

Then, click on `Options -> Connection` and select your LimeSDR. When the connection has been established, click on `Modules -> Programming -> Program` and let the process finish.