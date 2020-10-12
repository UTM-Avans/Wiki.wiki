# Project background
In the world of aviation, all the planes can be tracked and followed using GPS and websites to display these because the aviation world comes with risks if rules and procedures aren’t followed. For most of the last era, this wasn’t a problem, but in the last decade more and more drones are being controlled by amateurs, and most of the time you have no idea who the drone owns or where it flies. UTM-Europe already solves this problem for drones under their control, they designed a remote-id device with the mangOH Yellow. This remote-id is already compatible with the mavlink protocol. UTM-Europe is a small company based in the Netherlands that is a holding company for multiple drone companies, all owned and operated by one person. At the moment the majority of the amateur drone market is in the hands of Dji. So to make their services more widely available they want to include drones from Dji under their control. 

# Project description
The goal of this project is to intercept the control signals of a drone, send the information to the internet and, by using our RemoteID controller, take over the control of the drone. Drones are often controlled by using a smartphone app. By programming a sort of VPN we wish to intercept the control data. This data can then be sent to our servers. Software needs to be designed that can run on our RemoteID. The software needs to collect the data from our servers and take control of the drone. Telemetry data sent back from the drone to the app, goes to our servers and then through the VPN layer that’s sends the data to the app. In other words: the drone pilot doesn’t notice that he is not communicating directly with his drone.

# Problem description



## Table of contents
- 1 Projectinfo
    - 1.1 Approach
    - 1.2 Project Monitoring and Control
    - 1.3 Risks
- 2 Findings
    - 2.1 Summary 
    - [2.2 Research](./Research)
    - 2.3 Concepts
        - [2.3.1 Concept 1: App](./Concept-%231:-App)
        - [2.3.2 Concept 2: Middleman](./Concept-%232:-Middleman-(Remote-ID))
        - [2.3.3 Concept 3: Framework](./Concept-%233:-Framework)
- 3 Conclusion & recommendations
    - 3.1 Conclusion
    - 3.2 Recommendations
