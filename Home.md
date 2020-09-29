# Project description
The goal of this project is to intercept the control signals of a drone, send the information to the internet and, by using our RemoteID controller, take over the control of the drone. Drones are often controlled by using a smartphone app. By programming a sort of VPN we wish to intercept the control data. This data can then be sent to our servers. Software needs to be designed that can run on our RemoteID. The software needs to collect the data from our servers and take control of the drone. Telemetry data sent back from the drone to the app, goes to our servers and then through the VPN layer that’s sends the data to the app. In other words: the drone pilot doesn’t notice that he is not communicating directly with his drone.

## Table of contents
- [Research](./Research)
- Concepts
    - [Concept 1: App](./Concept-%231:-App)
    - [Concept 2: Middleman](./Concept-%232:-Middleman-(Remote-ID))
    - [Concept 3: Framework](./Concept-%233:-Framework)