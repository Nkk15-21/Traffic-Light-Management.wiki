# Tarkvara arendamine linnafooride juhtimiseks
* ## [Ideas](https://github.com/Nkk15-21/Traffic-Light-Management/wiki/Ideas)
> 1. Using machine learning to predict traffic congestion
> 2. Automatic adaptation of signals based on data
> 3. Integration with navigation services (Google Maps API, Waze)
> 4. Recognition of emergency situations using cameras
> 5. Development of a mobile application

***

* ## [To Do](https://github.com/Nkk15-21/Traffic-Light-Management/wiki/To-Do)
> 1. Define system architecture
> 2. Design UI mockup for the user interface
> 3. Set up server infrastructure (Backend, API)
> 4. Create a PostgreSQL database
> 5. Configure connection to IoT devices (sensors, cameras)
> 6. Conduct risk analysis for the project

***

* ## [In Progress](https://github.com/Nkk15-21/Traffic-Light-Management/wiki/In-Progress)
>1. Implementing the signal optimization algorithm (Python, TensorFlow)
>2. Developing the frontend interface (React.js)
>3. Developing API for data exchange (Flask, FastAPI)

***

* ## [Testing/Review](https://github.com/Nkk15-21/Traffic-Light-Management/wiki/Testing-Review)
> 1. Unit tests for API (PyTest, Postman)
> 2. UI cross-browser compatibility testing
> 3. Latency check in sensor data processing

***

* ## [Done](https://github.com/Nkk15-21/Traffic-Light-Management/wiki/Done)
> 1. API documentation written
> 2. CI/CD setup for automatic deployment
> 3. Database successfully tested

***

***

## ** Risk Management**

| **Risk** | **Consequence** | **Probability** | **Impact** | **Solution** |
|----------|---------------|----------------|-------------|------------|
|  Incorrect API settings | System fails to receive data | Medium | High | Additional API testing |
|  Sensor failure | System cannot respond to traffic | Low | High | Use backup sensors |
|  Algorithm errors | Incorrect signal switching | High | High | Load testing of algorithms |
|  Server overload | System becomes unresponsive | Medium | High | Implement load balancing |
|  Data corruption | Loss of critical traffic data | Low | High | Regular backups and validation |
|  Power outage | Traffic system shutdown | Low | Critical | Use UPS and backup generators |
|  Network failure | No communication between devices | Medium | High | Redundant network paths |
|  Hardware malfunction | Sensors or cameras stop working | Medium | Medium | Scheduled maintenance |
|  Road construction | Unexpected changes in traffic patterns | High | Medium | Dynamic reconfiguration of signals |