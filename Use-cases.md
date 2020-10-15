### ********UC-1 Retrieve Air Quality Information based on Zip Code********

**Primary Actor:** Any user using AQRN to acquire air quality information.
 

**Description:** User inputs zip code in AQRN 


**Trigger:** User accesses AQRN web URL and enters zip code


**Preconditions:**

PRE-0. AQRN web URL must be accessible. 

PRE-1. User must access the web URL.

PRE-2. AQRN must contact  API.

**Postconditions:**	
POST-1. AQRN provides the user air quality information for zip code

**Normal Flow:**
1.0  
1.	User connects to AQRN web URL. 
2.	User inputs zip code into Zip Code input.
3.	AQRN requests air quality data based on zip code from  API.
4.	API provides air quality data based on zip code to AQRN. 
5.	AQRN populates the web interface with air quality data based on user inputted zip code.

**Alternative Flows:**	N/A

**Exceptions:**	
1.6 E1 Zip Code must exist.
1. Error must be handled if zip code does not exist.

**Priority:**	High

**Frequency of Use:**	High

***
### UC-2 Retrieve Air Quality Information based on City Name, State

**Primary Actor:** Any user using AQRN to acquire air quality information. 

**Description:** User inputs city name and state in AQRN 

**Trigger:**	User accesses AQRN web URL and enters City Name, State

**Preconditions:**	

PRE-0. AQRN web URL must be accessible.

PRE-1. User must access the web URL.

PRE-2. AQRN must contact  API.

**Postconditions:**
POST-1. AQRN provides the user air quality information for zip code

**Normal Flow:**
1.0  
1.	User connects to AQRN web URL. 
2.	User inputs City Name, State into respective City Name and State input.
3.	AQRN requests air quality data based on City Name and State from  API.
4.	 API provides air quality data based on City Name and State to AQRN. 
5.	AQRN populates the web interface with air quality data based on user inputted City Name and State.

**Alternative Flows:**	N/A

**Exceptions:** 
1.6 E1 City Name and State must exist.
1. Error must be handled if City Name and State do not exist.

**Priority:** High

**Frequency of Use:** High

***
### UC-3 Display 10 Most Populated US Cities Air Quality Information

**Primary Actor:**	Any user using AQRN to acquire air quality information. 

**Description:** User accesses AQRN web URL to view 10 most populated US cities air quality information.

**Trigger:** User accesses AQRN web URL to view data. 

**Preconditions:**	

PRE-0. AQRN web URL must be accessible. 

PRE-1. User must access the web URL.

PRE-2. AQRN must contact  API.

**Postconditions:** 
POST-1. AQRN provides the user air quality information for zip code

**Normal Flow:**
	1.0
1.	User connects to AQRN web URL. 
2.	AQRN requests air quality data based on from  API for top 10 most populated US cities air quality list. 
3.	API provides air quality data to AQRN based on for top 10 most populated US cities air quality list.  
4.	AQRN populates the web interface with top 10 most populated US cities air quality list.

**Alternative Flows:**	N/A

**Exceptions:**
1.6 E1 City Name and State must exist.
1. Error must be handled if City Name and State do not exist.

**Priority:** Medium

**Frequency of Use:** Medium

***
### UC-4 Remember City

**Primary Actor:** Any user using AQRN to acquire air quality information. 

**Description:** User accesses AQRN web URL and selects “Remember my city”.

**Trigger:** User accesses AQRN web URL to view data on stored city. 

**Preconditions:**	

PRE-0. AQRN web URL must be accessible. 

PRE-1. User must access the web URL.

PRE-2. AQRN must contact  API.

**Postconditions:**	

POST-1. AQRN provides the user air quality information for zip code

**Normal Flow:**
1.0	 

2.	User connects to AQRN web URL. 

3.	The user searches AQRN uses either zip code or city and state name.

4.	AQRN requests air quality data based on from  API.

5.	API provides air quality data to AQRN. 

6.	User selects “Remember My City” cookie. 

7.	AQRN stores user cookie. 

**Alternative Flows:**	N/A

**Exceptions:**	1.6 E1 Zip code or City and State Name must exist. 
   1. Error must be handled if City Name and State do not exist.

**Priority:** Medium

**Frequency of Use:** Medium


