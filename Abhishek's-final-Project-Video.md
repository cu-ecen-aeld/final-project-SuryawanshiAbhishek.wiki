# Overview:

* This page provides an overview of work done by Abhishek Suryawanshi in AESD Final Project

# Video Link:

# Video Outline:

* Setup the required Yocto environment on Raspberry pi 4.
* Setup the required Wifi, SSH configuration to enable wifi support for the Raspberry pi 4.
* Added wifi init-script which detects and connects fixed wifi at startup. 
* Enabled the NTP support for a yocto environment and added ntp init-script to modify ntp.conf at boot.  
* Enabled the I2C support for a yocto environment and autoload the I2C module at boot.
* Interfaced the user-space application for the HTUD21 Humidity sensor and created the recipe for adding the package to the image.
* Modified the client code to timestamp the sensor's measurement value.
* Project Demonstration.

# Challenges:

* Understanding the yocto build system to bring-up the raspberry-pi.
* Getting the I2C-based HTUD21 sensor up and running.
* Setting up the yocto recipe for a reference using file based approach as opposed to the github based repo.
* Setting up NTP support for real-time computation and init-script addition to modify ntp.conf/ wpa_supplicant.conf at boot

# Lessons Learned:

