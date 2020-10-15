ID and Name:	UC-1 Retrieve Air Quality Information based on Zip Code

Primary Actor:	Any user using AQRN to acquire air quality information. 

Description:	User inputs zip code in AQRN 

Trigger:	User accesses AQRN web URL and enters zip code

Preconditions:	
PRE-0. AQRN web URL must be accessible. 
PRE-1. User must access the web URL.
PRE-2. AQRN must contact  API.

Postconditions:	
POST-1. AQRN provides the user air quality information for zip code

Normal Flow:	1.0  
1.	User connects to AQRN web URL. 
2.	User inputs zip code into Zip Code input.
3.	AQRN requests air quality data based on zip code from  API.
4.	API provides air quality data based on zip code to AQRN. 
5.	AQRN populates the web interface with air quality data based on user inputted zip code.

Alternative Flows:	N/A

Exceptions:	1.6 E1 Zip Code must exist.

1. Error must be handled if zip code does not exist.

Priority:	High
Frequency of Use:	High


***


