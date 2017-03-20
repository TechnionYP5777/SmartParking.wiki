**8.1 Into**

In this wiki page, We will describe our use of the Google Maps API.
One of the main goals in our Project is to provide the closest free parking slot to a specific destination that is available and suitable to the user's sticker type. In order to find the closest slot we needed some service that can measure walking time from the parking slot to the destination. Each parking slot is represented by latitude and longitude on the map. The possible destinations are also represented at the same way.

**8.2 What is Google Maps Distance API**

The Google Maps Distance API is service that provides travel distance and time from origin to destination.
The results given by this API are based on the recommended route from the origin to the destination. 

**8.3 How does it work?**

You access the Google Maps Distance API through an HTTP interface and the parameters are passed via the URL separated by &.
As response to the HTTP request you get a JSON(JavaScript Object Notation) containing the distance and time.
The relevant parameters to our uses are origins, destinations, key, mode.
In order to user this service you have to register and get a key for yourself.
Registration is available at the following URL: https://developers.google.com/maps/documentation/distance-matrix/get-api-key
The origins, destinations are represented by pairs of latitude and longitude separated by comma(,).
In order to get the results in waling mode we will add the mode=walking to the URL.
The mode parameter is optional, the default mode is driving.

This is the structure of the URL:
https://maps.googleapis.com/maps/api/distancematrix/json?units=metric&origins=YOUR_ORIGIN&destinations=YOUR_DESTINATION&key=YOUR_API_KEY&mode=YOUR_MODE

**8.4 Example**

Lets say we want to get the distance and time from the upper parking area of Taub to the Neve-Shanan gate.
The location at the parking area is 32.777211, 35.021250.
The location of the gate is 32.778663, 35.015757.
I got both locations via the google maps website:

[![GOOGLE MAPS.jpg](https://s28.postimg.org/f1b0qbbwd/GOOGLE_MAPS.jpg)](https://postimg.org/image/s5gl303y1/)

We will request the following:
https://maps.googleapis.com/maps/api/distancematrix/json?units=metric&origins=32.777211,35.021250&destinations=32.778663,35.015757&key=YOUR_API_KEY

And the response will be:

[![REPLY.jpg](https://s27.postimg.org/tuvgccqr7/REPLY.jpg)](https://postimg.org/image/ssl9tt7xr/)

As you may see, the distance is 680 meters and the time is 109 seconds.