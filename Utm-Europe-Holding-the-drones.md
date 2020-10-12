# Project background
In the world of aviation, all the planes can be tracked and followed using GPS and websites to display these because the aviation world comes with risks if rules and procedures aren’t followed. For most of the last era, this wasn’t a problem, but in the last decade more and more drones are being controlled by amateurs, and most of the time you have no idea who the drone owns or where it flies. UTM-Europe already solves this problem for drones under their control, they designed a remote-id device with the mangOH Yellow. This remote-id is already compatible with the mavlink protocol. UTM-Europe is a small company based in the Netherlands that is a holding company for multiple drone companies, all owned and operated by one person. At the moment the majority of the amateur drone market is in the hands of Dji. So to make their services more widely available they want to include drones from Dji under their control. 

# Project description
The scope of this project is to make a proof of concept to see the possibilities of drones passing their location on to the backend. When this location isn’t sufficient the possibility to let them return from their original point or steering them in the right direction.

# Problem description
## Main research question
How can we collect DJI drone telemetry and steer the drone accordingly to the safety norms provided by UTM-Europe?

## Sub research questions
- How and to what extent can you collect telemetry data and control DJI drones?
- How can telemetry data of a drone be stored securely and safely being accessed?
- When collecting telemetry data and controlling the drone, what is the best way of connecting with the drone?
- When the wifi or cellular connection is cut off, what is the course of action until the connection is restored?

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
