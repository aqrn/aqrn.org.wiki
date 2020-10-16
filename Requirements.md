# Business
* Provide air quality data to users to enable them to take proper precautions to not irritate asthma or other respiratory problems

# User
* MUST
  * Let the user input their location
* SHOULD
  * Let the user save their location

# Functional
* MUST
  * Accept a zip code from the user
  * Ensure the zip code is valid
  * Display a single AQI rating for the requested city
  * Display all air quality data received for the requested city
  * Handle data for the following pollutants: O3, pm25, pm10, co, no2, so2
  * Display health recommendations for the requested city
  * Display a category for the for the requested city's AQI rating (eg. 1 = unhealthy, 6 = healthy)
  * Display a key for all possible AQI categories 
  * Make the AQI category for the requested city available as body class for CSS styling
  * Handle when the API returns with nothing for the requested city
* SHOULD
  * Display historical data for the requested city
  * Display data for additional US cities (eg. 10 most populated cities)
* COULD
  * Accept a city name and state from the user and convert to zip for API request

# Nonfunctional
* MUST
  * Maintain 99.9% uptime 

# Interface
* MUST
  * Request air quality data for the requested city via API call
  * Receive air quality data in JSON format

# Design
* MUST
  * Use responsive, mobile-first layout
  * Display correctly in all modern desktop and mobile browsers

# Legal
* MUST
  * Display notice that air quality data is from a third-party source 
  * Display cookie consent notice if cookies are used

# Security
* MUST
  * Store sensitive development keys/passwords offline
  * Install SSL security certificate
* SHOULD
  * Set secure cookies if cookies are used
