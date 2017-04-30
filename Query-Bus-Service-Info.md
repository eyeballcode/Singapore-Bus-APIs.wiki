# `/bus/services/:service/info`

This API allows you to quickly query information on a bus service. As bus routes won't change much, the results are cached for 24 hours.

# Response Format

A typical format looks like this:


    {
	  "operationDays": [  // Days that the services operates.
		"Weekdays",
		"Saturdays"
	  ],
	  "operationTimings": {  // Timings for the service on its operation days
		"Weekdays": {
		  "1": { // For direction 1
			"firstBus": "0600", // The first bus to leave the interchange
			"lastBus": "2000" // The last bus to leave the interchange
		  },
		  "2": { // For direction 2
			"firstBus": "0600",
			"lastBus": "2000"
		  }
		},
		"Saturdays": {
		  "1": {
			"firstBus": "0600",
			"lastBus": "2000"
		  },
		  "2": {
			"firstBus": "0600",
			"lastBus": "2000"
		  }
		}
	  },
	  "operator": "SMRT Buses", // The PTO which operates this service
	  "terminals": [
		"Woodlands Temp Int", // Terminal 1
		"Choa Chu Kang Int" // Terminal 2, non existent if loop service
	  ],
	  "frequency": { // Frequency of service at various times
		"0630 - 0830": { // From 0630 - 0830
		  "1": "07 - 10", // Direction 1 comes every 7-10min
		  "2": "09 - 11" // Direction 2 comes every 9-11min
		},
		"0831 - 1659": {
		  "1": "07 - 14",
		  "2": "09 - 14"
		},
		"1700 - 1900": {
		  "1": "11 - 13",
		  "2": "09"
		},
		"After 1900": {
		  "1": "11",
		  "2": "09 - 10"
		}
	    }
	}

