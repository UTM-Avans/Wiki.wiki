# Concept 1: App

![concept1](https://github.com/UTM-Avans/Wiki/raw/master/img/concept1.jpg)

## Description
In this concept, a universal application for the phone will be created for all platforms (as a concept it will be created for android). This application will block the data send by the standard drone controller application so that the user has the use of the universal application to control their drones. The UTM application will be connected to a backend, this backend will handle the **Remote-id**, **Remote control**, **Database**, **Frontend**.

* **Remote ID** In here the user will have to fill in information about themself and the drone they are using.
* **Remote control** The user input will be stopped and a third party can control the drone when the drone is entering a no-fly zone.
* **Database** In here all of the information will be stored, for example, the remote-id and the locations the drone has flown too.
* **Frontend** This will show in real-time where every drone is flying and by whom.


If there no internet connection the user is not allowed to fly the drone as there is no way of showing where the drone is for nearby aircraft's.

It's not possible to execute this concept due to the issues:
- iOS does not allow taking over USB devices
- Android does only allow one app to connect with a USB device. This means there is no way to make an app that takes control over the vendor app like the DJI app.