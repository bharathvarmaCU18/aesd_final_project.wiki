
## Bharath's Final Project Video

### Overview

This page provides an overview of Bharath's contribution to the AESD Final Project.


### Video Outline

See https://drive.google.com/drive/folders/1BAehbXj5YXtWJpHpL4F6fmC-wWbj3m0H?usp=drive_link

The video demonstrates:

- Setup of Yocto and build steps.
- demonstration of live camera streaming and remote streaming on the QT app on Nano.

### Challenges

My most difficult challenges when implementing this project were:

- Finding the right version of Tegra for our yocto build image
- Resolving the library dependencies for QT application on Nano
- Difficulty compiling the right packages with the right version in our yocto repository for the project development

### Lessons Learned

The most important topics I learned from this project were:

- Learned the complete Yocto setup for building an image for Jetson Nano with GUI. Explored various files in the deploy/images/ folder to flash the image, go through the JSON file that shows the parameters of our image, and the manifest file that shows all the included packages.
- Integrated QT QML and CPP to create a user interface to stream live camera feed, and used gstreamer to stream it over the network.
- Explored QT development on the target Nano.
