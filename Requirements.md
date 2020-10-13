# aqrn.org requirements

# Business Requirements
* Provide air quality data to users to aid them in not irritating asthma or other respiratory problems

# Common Requirements
* Initial screen will instruct users to input their zip code or city in a text box
* “No data found” screen will show if API returns with nothing
* If API returns appropriate data, screen will show:
* Air quality of zip code or city
* List of 10 most populated US cities’ current air quality
* Recommendations based on current air quality
* Previous week’s historical air quality data
* Color key of air quality of inputted zip code
* “Back button” to input another zip code

# Data Requirements

# Functional Requirements
* Accept zip code 
* Accept city name (backend converts to zip for API request)
* Display recommendations based on level
* Display color key (air quality levels 1-6)
* Display “no data found” screen if API returns with nothing
* Display list of 10 most populated US cities current air quality list at bottom of page or on separate page
* Load data for the city user enters 
* Use “remember my city” cookie
* Display historical data for user entered city below current days results (last 7 days)

# Implementation Requirements
* Provide documentation or directions to users

# Interface Requirements
* Request current air quality data from AirNowApi based on zip code inputted by user
* Receive AQI value for various air quality parameters
* Request previous week’s air quality data from AirNowAPI based on zip code
* Receive AQI values of various parameters for previous week
* Request data from AirNowApi for 10 pre-programmed zip codes for major cities
* Receive AQI values for 10 cities for various air quality parameters

# Legal Requirements
* Note to users that the AirNow API is not fully validated

# Nonfunctional Requirements

# User Requirements
* Input zip code to retrieve air quality data
* Input city name to retrieve air quality data

# Security Requirements
* Secure cookies?


