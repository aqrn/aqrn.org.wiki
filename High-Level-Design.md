### Security
* AQRN will ensure that the user cannot input anything other than a zip code or city name. 
* AQRN will use Secure cookies.

### Hardware
* AQRN will run in a web browser on any web-enabled hardware.

### User Interface

### Internal Interface

### External Interface
* AQRN will send a request to the appropriate AirNow API feeds with the zip code, format and distance.
* AQRN will receive JSON file with the appropriate observations.

### Architecture
For this project, we are using a client/server architecture. The AQRN program provides the interface between the client (or user) and the server (the Air Now API).  It will receive the inputted data from the user through the user interface, put it in the appropriate format for the AirNow API, receive the response from AirNow API and display the results to the user.

### Database
No database is necessary for our project.