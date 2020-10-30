# Technical
The backend is built in Java with the Spring Boot framework. This is a popular production-grade application. The backend application connects with all the parts of the system(app, frontend, Raspberry Pi). The Spring Boot version is 2.3. Next here there is a code overview and the API routes that will be used.

# Class diagram
![Backend overview](https://github.com/UTM-Avans/Wiki/blob/master/img/Backend%20classes%20overview.png)


# API routes
| URL | Method | Role | Description |
|-----|--------|------|-------------|
| /auth/login | POST | Guest | Login with username and password |
| /auth/register  | POST | Guest | Register as a new user |
| /drones | GET | Admin, Viewer | Get a list of drones |
| /drones | POST | Admin | Create a new drone |
| /drones/:id | GET | Admin, Viewer | Show information of a drone |
| /drones/:id | PUT | Admin | Update information of a drone |
| /drones/:id | DELETE | Admin | Delete a drone |
| /drones/:id/telemetry | GET | Admin, Viewer | Get the telemetry date of a drone |
| /users | GET | Admin, Viewer | Get a list of users |
| /users | POST | Admin | Create a new user |
| /users/:id | GET | Admin, Viewer | Get information of a user |
| /users/:id | PUT | Admin | Update information of a user |
| /users/:id | DELETE | Admin | Delete a user |
| /users/:id/drones | GET | Admin, Viewer | Get all drones of a user |
| /users/:id/drones/:id | GET | Admin, Viewer | Get a drone of a user |
| /users/:id/drones/:id/telemetry | GET | Admin, Viewer | Get the telemetry of a drone of a user |
| /user | GET | Pilot | Get user information of the logged in pilot |
| /user | PUT | Pilot | Update user information of the logged in pilot |
| /user/drones | GET | Pilot | Get a list of owned drones of the logged in pilot |
| /user/drones | POST | Pilot | Create a new drone for the logged in pilot |
| /user/drones/:id | GET | Pilot | Get a drone of the logged in pilot |
| /user/drones/:id | PUT | Pilot | Update a drone of the logged in pilot |
| /user/drones/:id | DELETE | Pilot | Delete a drone of the logged in pilot |