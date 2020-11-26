### Unit Testing
* Does the app ensure that the zip code is valid?
* Test City constructor
  * Error detection has been added to check for failure when initializing a City object
  * An error screen displays if City object is unable to init
<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/error_city-object-init-failed.png" width=450px style="display:block;" />

* Make sure city fields match what was returned in the API query
* Ensure that incorrect zip codes bring up the “No results found!” error message
* Ensure that parse_realtime_report converts “Unhealthy for Sensitive Groups” to “Mildly Unhealthy”
* Test request_realtime_report( )
* Test request_historical_report( )
* Test get_populated_city_reports( ) - ensure that it gets results for all of them
* Test load - what happens when more than 500 api calls are made within an hour?
  * One version of a load test was preformed manually by adding 500+ codes to the zip_codes list in the `get_populated_city_reports()` function and disabling the requests_cache
  * If the API responds with a status code of 429, the limit has been reached, and an error screen will display
<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/error_API-overloaded.png" width=450px style="display:block;" />

### Integration Testing

### Automated Testing
* Test load


### Component Interface Testing
* Make sure main program is properly requesting data from AirNow
* Make sure main program is receiving correct data from AirNow
* Ensure that view.py is properly receiving city reports and displaying them in index.html
* Ensure that view.py is properly receiving previous day results for current city and displaying as graph
* Ensure that view.py is properly receiving current results for current city and displaying in index.html
* Ensure that index.html displays proper message when no results are returned for zip code


### System Testing
* Verify that main screen looks correct
* Click on each city in “top 10” city list and verify that links work/display information
* Search valid zip code and visually verify results
* Search invalid zip code and visually verify results


### Acceptance Testing
* Does the app display the max AQI index?
* Does the app display all the air quality information received?
* Does it display health recommendations?
* Does it display a color key for AQI?
* Does it display correctly in desktop and mobile browsers? (Firefox, Chrome, Safari, Edge, iOS, Android, etc.)
* Does it display notice that air quality data is from a third-party source?
* Does it have an SSL security certificate?
* Does it store sensitive development keys/passwords offline?

