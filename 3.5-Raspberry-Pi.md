In the fourth concept, we talk about the usage of an onboard android device so that we can use the DJI Mobile SDK. A simple device that supports android is the Raspberry Pi.

## Android on a Pi
The Raspberry Pi is built to run Linux and is powered by an ARM processor. Most if not all smartphones also have processors based on ARM. Due to this, it's possible to run Android on a Pi. There are two popular Android-based OSes for the Pi 3 and 4:
- [emteria.OS](https://emteria.com)
- [LinageOS (unofficial)](https://konstakang.com/devices/rpi3/LineageOS16.0/)

### emteria.OS
emteria.OS is focussed to be an industrial android os. They offer some enterprise features such as:
- Device configuration
- Remote updates
- Application control
- Data monitoring

### LineageOS
Unlike emteria.OS, LinageOS is a fully open-sourced OS and is free to use. It offers a close to stock Android experience and does not install any bloatware. Even things as the play store are not installed by default.
There is no official release of LineageOS for the Pi's, however, there is currently a community-maintained project for both the Pi 3 and 4. It is currently not recommended to use a Pi 4 yet as there is no hardware acceleration available for the 4. The Pi 3 however is fully supported.

## Installing Android
The next semester will be used to determine which of the two OS's works best and whether the Pi 3 or 4 will be used.
emteria.OS seems to have a configuration tool that builds an image that can be flashed with balenaEtcher.
The LinageOS image is pre-built and can also be flashed using balenaEtcher.

## The App
The idea is to have a simple Android app that serves as a simple proxy between the drone and the UTM-Backend. The app will be simple and will most likely only contain simple controls to connect with a drone. Everything else will be controlled by the main app and backend.

### Concept
The concept of the app can be seen below\
![concept](https://github.com/UTM-Avans/Wiki/raw/master/img/raspberry-pi-app-concept.png)\
The concept might seem rather simple, however, the app is almost fully autonomous, the only thing an end-user will have to do is press the connect button. After this, the app will connect to the backend from where the backend will take over.