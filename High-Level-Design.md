### Security
* AQRN will ensure that the user cannot input anything other than a zip code or city name. 
* AQRN will use Secure cookies.

### Hardware
* AQRN will run in a web browser on any web-enabled hardware.

### User Interface

**Home**

<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/home.jpg" width=800px />

**Home with user input**

<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/home-input.jpg" width=800px />

**Report**

<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/report.jpg" width=800px />

**Report with expanded color key**

<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/report-expanded-key.jpg" width=800px />

### Internal Interface
* We are planning to follow a three layered client/server architecture so the user interface and the logic layer will be the only internal interactions.
* Since we only have one team of three people, there will be no team interactions.

### External Interface
* AQRN will send a request to the appropriate AirNow API feeds with the zip code, format and distance.
* AQRN will receive JSON file with the appropriate observations.

### Architecture
For this project, we are using a layered client/server architecture with Python/Django and an external API. The Django framework will provide the logic layer between the server (Air Now API) and the client (user). The AQRN program will receive the requested city from the user via an HTML form input. It will then use Python to format the user input appropriately for the AirNow API and make the API request. Finally, it will format the API response appropriately and display the results to the user in their web browser.

### Reports/Output
* No reports or other output are necessary for our project.

### Database
No database is necessary for our project, as we are pulling data from an external database via the AirNow API.

### Data Flow Diagram
<img src="https://github.com/aqrn/aqrn.org/blob/main/Diagrams/CSC470-Data-Flow.png" width=400px />

### Class Diagram
<img src="https://github.com/aqrn/aqrn.org/blob/main/Diagrams/CSC470-Class-Diagram.png" width=400px />

### Activity Diagram
<img src="https://github.com/aqrn/aqrn.org/blob/main/Diagrams/CSC470-Activity-Diagram.png" width=400px />
