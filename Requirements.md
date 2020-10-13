# Business
* Provide air quality data to users to enable them to take proper precautions to not irritate asthma or other respiratory problems

# User
* MUST
  * Let user input their location
* SHOULD
  * Let user save their location

# Functional
* MUST
  * Accept zip code from user
  * Ensure zip code is valid
  * Display a single AQI rating based on user input
  * Display all data received based on user input
  * Handle data for the following pollutants: O3, pm25, pm10, co, no2, so2
  * Display health recommendations based on user input
  * Display color key for AQI categories 
  * Make AQI category based on user input available as body class for CSS styling
  * Display message if API returns with nothing based user input

* SHOULD
  * Display historical data based on user input
  * Display list of current data for additional US cities
* COULD
  * Accept city name from user

# Nonfunctional
* MUST
  * Maintain 99.9% uptime 

# Interface
* MUST
  * Request air quality data for user inputted location via API call
  * Receive air quality data in JSON format

# Design
* MUST
  * Use single-page, responsive, mobile-first layout
  * Must be accessible in all modern desktop and mobile browsers

# Legal
* MUST
  * Display notice that data is from a third party source 
  * Display notice if cookies are used

# Security
* MUST
  * Store sensitive development keys/passwords offline
  * Install SSL security certificate
* SHOULD
  * Set secure cookies if cookies are used
