# `/bus/services/:service/stops`

This API allows you to view the bus stops of a bus service. Do note that this only applies to services run by PTOs. (Blame transitlink not me) Again, this service is cached for 24 hours.

# Response Format

Your typical response is as such:

	{
	  "stops": {
		  "1": [{ // Stops for direction 1
			  "distance": "0.0", // Distance from int. Good for fare calculators
			  "busStopCode": "46009", // Bus stop code
			  "busStopName": "Woodlands Temp Int" // Description of bus stop
		  }],
		  "2": [{ // Stops for direction 2
			  "distance": "0.0",
			  "busStopCode": "44009",
			  "busStopName": "Choa Chu Kang Int"
		  }]
	  }
	}