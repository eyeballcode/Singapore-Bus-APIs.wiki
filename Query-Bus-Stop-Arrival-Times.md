# `/bus/timings/:busStop`

This API allows you to query arrival times for bus stops. Do note that timings are cached for 15 seconds, with the caching status given under `isCached`. 

# Response Format

A standard response will look as such:

	{
	  "services": [
	    "1"  // List of services serving the stop
	  ],
	  "timings": { // Timings for bus services, eg timings['66B']
	    "1": {
	      "availableBuses": 1,
	      "buses": [ // Will only ever be the length of availableBuses
	        {
	          "arrival": "2017-04-30T15:48:00.000Z", // Arrival time
 	          "secondsToArrival": 50, // Seconds to arrival
	          "load": "Seats Available", // Bus load
	          "isWAB": true // If is WAB bus
	        }
	      ]
	    },
	  "isCached": false // If result is cached
	}