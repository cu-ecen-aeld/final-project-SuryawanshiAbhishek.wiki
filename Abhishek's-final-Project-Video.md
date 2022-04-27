# Overview:

* This page provides an overview of work done by Abhishek Suryawanshi in AESD Final Project - Indoor Ambience Parameters Sensing

# Video Link:
  Click [here](https://drive.google.com/file/d/1TxYgilUFLfdwMJ2R_Dr9QA_QOFN6tWgt/view?usp=sharing) for demo video
# Video Outline:

* Setup the required Yocto environment on Raspberry pi 4.
* Setup the required Wifi, SSH configuration to enable wifi support for the Raspberry pi 4.
* Added wifi init-script which detects and connects fixed wifi at startup. 
* Enabled the NTP support for a Yocto environment and added ntp init-script to modify ntp.conf at boot.  
* Enabled the I2C support for a Yocto environment and autoload the I2C module at boot.
* Interfaced the user-space application for the HTUD21 Humidity sensor and created the recipe for adding the package to the image.
* Modified the client code to timestamp the sensor's measurement value.
* Project Demonstration.

# Challenges:

* Understanding the Yocto build system to bring-up the raspberry-pi.
* Getting the I2C-based HTUD21 sensor up and running.
* Setting up the Yocto recipe for a reference using file based approach as opposed to the github based repo.
* Setting up NTP support for real-time computation and init-script addition to modify ntp.conf/ wpa_supplicant.conf at boot

# Lessons Learned:

* Learned about the agile methodology, markdown language, and importance of scrum system works as well as usage of github in issue tracking.
* Board bring-up using customized embedded Linux image.
* Understood various powerful features of Yocto over Buildroot and the importance of an incremental build approach.
* Learned how to create Yocto recipes, meta-layers, and init-scripts. 
* Researching before working can significantly reduce the number of issues that could arise.
