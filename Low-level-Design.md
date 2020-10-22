## User input
The user will enter their zip code into an HTML5 `tel` input to capture a 5-digit zip code with leading zeros.

```
<input type="tel" id="zip_code" name="zip_code" placeholder="55555" pattern="[0-9]{5}" required />
```

## City class
After obtaining a zip code from the user, the AQRN program will initialize a new instance of the `City` class. 

### Constructor
* Integer parameter (zip code)
* Initialize all pollutant properties to `-1`
* Makes API request via class methods

### Methods

* **request_realtime_report()**
  * method description
* **request_historical_report()**
  * method description

### Properties

If the API responds with an AQI for a pollutant, the method will save it to the class property. If there is no data for a pollutant, its property will remain `-1`.
* O3
* pm25
* pm10
* co
* no2
* so2

## Handling variances in the API response

The AQRN City class will  

From AirNowAPI FAQ: 

> Air quality agencies issue air quality forecasts to the public via reporting areas; however, forecasts are not necessarily available for all reporting areas. In addition, the forecast for each reporting area is unique:
>
> * Forecasts may not be issued every day or may be seasonal (e.g. winter or summer only).
> * Forecasts may cover from one to six days.
> * Forecasts may cover one or more pollutants (e.g. ozone, PM2.5).
> * Forecasts may include an AQI number (e.g., 51) or simply an AQI category (e.g., Moderate or Unhealthy).
> * A forecast discussion may or may not be included.

Possible return values (pollutants) that must be handled: O3, pm25, pm10, co, no2, so2

From the EPA site:

> The U.S. Clean Air Act requires EPA to set National Ambient Air Quality Standards for six common air pollutants. These pollutants (known as "[criteria pollutants](https://www.epa.gov/criteria-air-pollutants)") are found all over the United States. They are particulate matter (often referred to as particle pollution), ground-level ozone, carbon monoxide, sulfur dioxide, nitrogen dioxide, and lead.

## Determining single AQI value when multiple pollutants (each with their own AQI) are reported

The AQRN program will use the highest AQI value as the main AQI for display purposes, following the example of an existing system, Plume Labs Air Quality app. The Plume Labs Air Quality app displays a single overall AQI value, as well as the AQI for each available pollutant. 

Tapping the overall AQI in the iOS app reveals the following text:
> The Plume AQI takes into account the concentrations of different harmful pollutants and its overall value comes from the level of whichever pollutant is currently having the greatest impact on your health. 

Sample response for zip code 44094:
```
"DateObserved","HourObserved","LocalTimeZone","ReportingArea","StateCode","Latitude","Longitude","ParameterName","AQI","CategoryNumber","CategoryName"
"2020-10-22 ","11","EST","Cleveland-Akron-Lorain","OH","41.0814","-81.519","O3","19","1","Good"
"2020-10-22 ","11","EST","Cleveland-Akron-Lorain","OH","41.0814","-81.519","PM2.5","54","2","Moderate"
"2020-10-22 ","11","EST","Cleveland-Akron-Lorain","OH","41.0814","-81.519","PM10","28","1","Good"
```

For the above response, the overall AQI would be 54, which falls in category 2 (moderate). A `cat2` class would be added to the body element for CSS styling.
