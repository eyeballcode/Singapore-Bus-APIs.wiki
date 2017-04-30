# `/bus/services/active`

This API allows you to know all the currently operating bus services. The results are cached are refreshed every 10min, with the refresh time under `lastRefreshTime`. Currently, the response is as so:

    {
      "currentlyActiveServices": // Lists all currently active services
      [
        "985D{1,2}" // Active service, format below
      ],
      "lastRefreshTime": "2017-04-30T16:19:20.131Z" // When the cache was last updated
    }

The format for the service is as so:

    sD{d}

Where `s` is the service and `d` is a list of the directions running.

Here, the service 985 is running on both directions.

A regex to parse this is `(.+)D\{(.+)}` 