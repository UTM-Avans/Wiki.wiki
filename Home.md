# Project background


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
