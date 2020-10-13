# Business
* Provide air quality data to users to enable them to take proper precautions to not irritate asthma or other respiratory problems

# User
* MUST
  * Let the user input their location
* SHOULD
  * Let the user save their location

# Functional
* MUST
  * Accept zip code from user
  * Display a single AQI rating 
  * Display full report details that contributed to the AQI
  * Display health recommendations based on user input
  * Display color key 
  * Display “no data found” screen if API returns with nothing based user input
  * Display historical data based on user input
  * Accept data for following pollutants: O3, pm25, pm10, co, no2, so2
* SHOULD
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
  * Display correctly in all modern desktop and mobile browsers

# Legal
* MUST
  * Display notice that data is from a third party source 

# Security
* MUST
  * Store sensitive development keys/passwords offline
  * Install SSL security certificate
* SHOULD
  * Set secure cookies if cookies are used
