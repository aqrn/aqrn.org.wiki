### Unit Testing
* Does the app ensure that the zip code is valid?
  * Yes - will not allow a zip code to be inputted if it doesn’t have five numbers and will return “no result” if the zip code is invalid.
* Test City constructor
  * Error detection has been added to check for failure when initializing a City object
  * An error screen displays if City object is unable to init
<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/error_city-object-init-failed.png" width=450px style="display:block;" />

* Test City constructor/parse_realtime_report - make sure city fields match what was returned in the API query
  * Yes, compared the results in the Air Now API manual query tool to the results returned by our query.
* Ensure that incorrect zip codes bring up the “No results found!” error message
  * Yes
* Ensure that parse_realtime_report converts “Unhealthy for Sensitive Groups” to “Mildly Unhealthy”
  * Yes
* Test request_realtime_report( )
  * Yes, tested using query tool (see above).
* Test request_historical_report( )
  * Yes, tested using query tool (see above).
* Test get_populated_city_reports( ) - ensure that it gets results for all of them
  * Yes, stepped through process using Pycharm's debug function.

### Integration Testing
* Test on various browers/devices
   * Yes, tested using Chrome, Safari, and Bing. Also tested using Android, Mac and Windows.

### Automated Testing
* Test load - what happens when more than 500 api calls are made within an hour?
  * One version of a load test was performed manually by adding 500+ codes to the zip_codes list in the `get_populated_city_reports()` function and disabling the requests_cache
  * If the API responds with a status code of 429, the limit has been reached, and an error screen will display
<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/error_API-overloaded.png" width=450px style="display:block;" />

* Test user load
  * Tested using Locust, generating 250 users (one per second) on a local machine using randomly generated zip codes.  The Locust code is also in the development branch of the repository. Results:
<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/Locust_Test.png" width=450px style="display:block;" />


### Component Interface Testing
* Make sure main program is properly requesting data from AirNow
   * Yes, compared to query generated in manual query tool on AirNow API website
* Make sure main program is receiving correct data from AirNow
   * Yes, compared to data generated in manual query tool on AirNow API website.
* Ensure that view.py is properly receiving city reports and displaying them in index.html
  * Yes, using Pycharm debugger and visual verification
* Ensure that view.py is properly receiving previous day results for current city and displaying as graph
  * Yes
* Ensure that view.py is properly receiving current results for current city and displaying in index.html
  * Yes
* Ensure that index.html displays proper message when no results are returned for zip code
  * Yes, using visual verification


### System Testing
* Verify that main screen looks correct
   * Yes
* Click on each city in “top 10” city list and verify that links work/display information
   * Yes
* Search valid zip code and visually verify results
   * Yes
* Search invalid zip code and visually verify results
   * Yes


### Acceptance Testing
* Does the app display the max AQI index?
  * Yes
* Does the app display all the air quality information received?
   * Yes
* Does it display health recommendations?
   * Yes
* Does it display a color key for AQI?
   * Yes
* Does it display correctly in a variety of browsers (Firefox, Chrome, Safari, Edge, etc.)?
  * Yes - Chrome, Safari and Bing.
* Does it display correctly in desktop and mobile browsers? (iOS, Android, etc.)
  * Yes
* Does it display notice that air quality data is from a third-party source?
  * Yes
* Does it have an SSL security certificate?
  * Yes
<img src="https://github.com/aqrn/aqrn.org/blob/main/UI/SSL_certificate.png" width=450px style="display:block;" />

* Does it store sensitive development keys/passwords offline?
  * Yes
