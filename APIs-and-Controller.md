# Backend API Routes


## Application Routes
These routes return information about this API.

### /api/v1/, methods = GET
Returns all services on this API.

## Driver Routes
These routes correspond to functionality for the driver application.

### /api/v1/vehicles/login/, methods = POST
Route for logging in a vehicle. Also provides the location of the vehicle when first logging in, which is used to begin assigning rides. Requires the following data to be present in the request:
`{
    "vehicle_id": string,
    "latitude": float,
    "longitude": float
}`

Possible responses include:
* If the vehicle is already logged in, returns a `400` code and `"msg": "Vehicle <vehicle_id> is already logged in`.
* If the vehicle_id was not registered with the agency through the web portal, returns a `404` code and `"msg": "Vehicle <vehicle_id> is not registered in this agency."`
* If the vehicle was successfully logged in, returns a `200` code and `"msg": "Successfully logged in <vehicle_id>"`

### /api/v1/vehicles/logout/, methods = POST
Route for logging out a vehicle. Requires the following data to be present in the request: 
`{
    "vehicle_id": string
}`

Possible responses include:
* If the vehicle_id was not logged in, returns a `404` code and `"msg": "Vehicle <vehicle_id> is not active."`
* If the vehicle was successfully logged out, returns a `200` code and `"msg": "Successfully logged out <vehicle_id>"`

### /api/v1/vehicles/, methods = GET, OPTIONS
Returns all currently active vehicles along with their assigned rides and individual URL.

A possible response is:
`
    "<vehicle_id>": {
        "vehicle_id": string,
        "lat": float,
        "long": float,
        "queue_url": string,
        "itinerary": array
    }
`

### /api/v1/vehicles/location/, methods = POST
Route for vehicles to update their location with the backend API. Requires the following to be present in the request:
`{
    "vehicle_id": string,
    "latitude": float,
    "longitude": float
}`

Possible responses include:
* If the vehicle was not logged in, returns `404` and `"msg": "Vehicle not logged in"`
* If the vehicle was logged in, returns `200`, `"msg": "Success"`

### /api/v1/vehicles/load_unload/, methods = POST
Route for marking passengers as onboard the vehicle, or as completed. Requires the following to be present in the request:
`{
    "ride_id": string,
    "vehicle_id": string,
    "type": "boarding" or "unloading"
}`

Possible responses include:
* If the vehicle was not logged in or the ride not registered, returns `404` and `"msg": "Vehicle or ride-request not found"`
* If the type is not "boarding" or "unloading", returns `400` and `"msg": "Command not recognized"`
* If the vehicle was logged in, the ride is registered, and the type is "boarding", returns `200`, `"msg": "Successfully onboarded"`
* If the vehicle was logged in, the ride is registered, and the type is "unloding", returns `200`, `"msg": "Successfully offboarded"`

### /api/v1/vehicles/pause/, methods = POST
Route for marking vehicle as not receiving requests. Requires the following to be present in the request:
`{
    "vehicle_id": string
}`

Possible responses include:
* If the vehicle was not active, returns `404` and `"msg": "Vehicle is not active"`
* If the vehicle was active, returns `200`, `"msg": "Successfully paused vehicle"`

## Ride Request Routes
These routes are used to book and service ride requests.

### /api/v1/rides/, methods = POST, GET, OPTIONS
This route is the bulk of ride requests. If the method is GET (or OPTIONS), returns all active ride requests. This is used for the dispatcher view to display active rides. Possible responses include:
* Returns all active ride requests, with code `200` and 
`"<request_id>": {
    "passenger": string,
    "driver": string,
    "pickup": string,
    "drop-off": string,
    "ETA": timestamp,
    "ETP": timestamp,
    "reqid": int
}`

If the method is POST, this route allows for passengers, dispatcher, or drivers to book rides. All requests to this endpoint require the following in the body:
`{ 
    "rideOrigin": "callIn" or "passenger" or "walkOn"
}`

Based on the origin of the request (callIn, passenger, or walkOn), different data is needed.
If this request came from the dispatcher view (as a call-in), requires the following data in the body:
`
    "rideOrigin": "callIn",
    "services": string,
    "pickupLocation": string,
    "dropoffLocation": string,
    "dropoffLat": float,
    "dropoffLong": float,
    "passengerFirstName": string,
    "passengerLastName": string,
    "passengerPhoneNumber": string,
    "numPassengers": int
`
and possible responses include:
* If <services> is not a valid service provided by this agency (registered through options), returns `404`, `"msg": "Service not found!"`
* If <services> is a valid service provided by this agency (registered through options), but it is not currently active (based on the service time), returns `400`, `"msg": "Service <services> is not currently active."`
* If the pickup location or the drop-off location are not serviced by this agency (based on the ranges and locations specified under settings), returns `400`, `"msg": "Service" <services> does not service <pickupLocation/dropoffLocation>`
* If the booking is successfully created, returns `200`, `Successfully created booking!`

### /api/v1/rides/passengers/, methods = GET, DELETE
If the method is GET, this route returns the details for a given ride. If the method is DELETE, this route deletes a given ride and marks it as canceled. Both methods require the following to be present in the request:
`{
    "ride_id": string
}`

Possible responses include:
* For GET, If the ride was not active, returns `404` and `"msg": "Is not an active ride"`
* For DELETE, If the ride was not active, returns `404` and `"msg": "Ride not found in active queues. Is the ride active?"`
* For GET, If the ride was active, returns `200` and nested dictionary with outer key <ride_id> and inner keys ["passenger", "driver", "pickup", "dropoff", "ETA", "ETP", "reqid"]
* For DELETE, If the ride was active, returns `200` and `"msg": "Successfully deleted ride_id"` for DELETE

### /api/v1/rides/drivers/, methods = GET
This route returns the queue for a driver with a given vehicle_id. Requires the following to be present in the request:
`{
    "vehicle_id": string
}`

Possible responses include:
* If the vehicle is not active, returns `404` and `"msg": "Vehicle not found in active queues. Is the vehicle logged in?"`
* If the vehicle is active, returns `200` and current queue as a nested dictionary with outer key <ride_id> and inner keys ["passenger", "driver", "pickup", "dropoff", "ETA", "ETP", "reqid"]

## Settings Routes
These routes are used by the agency web portal for settings.

### /api/v1/settings/vehicles/, methods = GET, POST, DELETE
This route stores information regarding vehicle name, capacity, and range. POST requires the following to be present in the request:
`{
    "vehicleName": string,
    "vehicleCapacity": int,
    "vehicleRange": int
}` DELETE requires the following to be present in the request:
`{
    "vehicleName": string
}`

### /api/v1/settings/pickups/, methods = GET, POST, DELETE
This route stores information regarding both pickup and drop-off locations. POST requires the following to be present in the request:
`{
    "locationName": string,
    "locationLatitude": float,
    "locationLongitude": float,
    "isPickup": bool,
    "isDropoff": bool
}` DELETE requires the following to be present in the request:
`{
    "serviceName": string,
    "locationName": string
}`

### /api/v1/settings/ranges/, methods = GET, POST, DELETE
This route stores information regarding both pickup and drop-off ranges. POST requires the following to be present in the request:
`{
    "rangeLatitude": float,
    "rangeLongitude": float,
    "rangeRadius": float,
    "isPickup": bool,
    "isDropoff": bool
}` DELETE requires the following to be present in the request:
`{
    "serciceName": string
}`

### /api/v1/settings/services/, methods = GET, POST, DELETE, PATCH
This route stores information regarding services and their time ranges. POST requires the following to be present in the request:
`{
    "serviceName": string,
    "startTime": "%H:%M",
    "endTime": "%H:%M"
}` DELETE requires the following to be present in the request:
`{
    "serviceName": string
}` PATCH requires the following to be present in the request:
`{
    "serviceName": string,
    "startTime": "%H:%M",
    "endTime": "%H:%M"
}`

### /api/v1/settings/faq/, methods = GET, POST, DELETE
This route stores information regarding frequently-asked questions for different services provided by this agency. POST requires the following to be present in the request:
`{
    "serviceName": string,
    "question": string,
    "answer": string
}` 
On success, returns {"msg": "Succesfully added Q&A"}, 200
DELETE requires the following to be present in the request:
`{
    "qid": integer
}` 
On success, returns {"msg": "Succesfully deleted Q&A with <qid>"}, 200
GET does not require anything to be present in the request, and returns:
`{
    "serviceName": {array of "qid": integer, "question": string, "answer": string}
}`

## Chatbot Routes
These routes are used by the passenger view to generate automated chatbot responses.

### /api/v1/chat/, methods = POST
This route communicates a passenger's message to the chatbot and returns an automated response. Requires the following to be present in the request:
`{
    "messages": list of strings
}`

# 3rd-Party APIs
## Google Route Optimization API
[Google's Route Optimization API](https://developers.google.com/maps/documentation/route-optimization/overview) is used in the backend to determine optimal passenger-vehicle assignments. The backend communicates with the Route Optimization API through the [client functions provided by Google](https://github.com/googleapis/google-cloud-python/tree/main/packages/google-maps-routeoptimization), which requires the user to set up a project and billing as described in Getting Started. The code that sets up the client for Route Optimization requests is linked [here](https://github.com/alportoricensis/Safe/blob/a6e2ebb87821090ceae3c00f510dde4df32e26e9/Safe_backend/safe_backend/api/utils.py#L86-L106). The code that handles Route Optimization models is linked [here](https://github.com/alportoricensis/Safe/blob/a6e2ebb87821090ceae3c00f510dde4df32e26e9/Safe_backend/safe_backend/api/utils.py#L112-L173). The backend passes in a ShipmentModel, which consists of: vehicles, including current coordinates, vehicle label, capacity limit and range; shipments (analogous to a single ride booking), including coordinates, number of passengers, pickup coordinates, drop-off coordinates, ride label, and time it takes to load and unload passengers. The code that handles parsing responses from Route Optimization is linked [here](https://github.com/alportoricensis/Safe/blob/a6e2ebb87821090ceae3c00f510dde4df32e26e9/Safe_backend/safe_backend/api/vehicles.py#L28-L43). This assigns rides to a vehicle by matching vehicle labels and shipment labels as returned by the Route Optimization API, while also updating estimated pickup and drop-off times.

## Google Gemini API
The backend utilizes the [Gemini API](https://aistudio.google.com) to implement the support chatbot feature. We use the Gemini 1.5 Pro model for its high intelligence and 2M token context length as well its advanced function calling support. The passenger frontend calls the api/v1/chatbot endpoint and passes the entire conversation history, then the backend uses the Gemini SDK to make a request to the Gemini API with the appropriate context and conversation history and it returns the completion. This is then returned to the frontend and displayed on the user's screen. To set this up, grab a key from [here](https://aistudio.google.com/apikey). Then put that key in the .env in your root project directory as GOOGLE_API_KEY=xyz. You can enable paid usage in the Google Cloud Console.  

## Google Maps Javascript API
The dispatcher front end utilizes the [Google Maps Javascript API](https://console.cloud.google.com/marketplace/product/google/maps-backend.googleapis.com?q=search&referrer=search) to obtain embeddable maps. As such, when a user navigates to the /dispatch/ page and selects a service with an already registered range, an embedded map will appear on the right side of the screen. In order to utilize this, the user needs to set up a google cloud project, enable Maps Javascript API, and add "REACT_APP_GOOGLE_MAPS_API_KEY=<key>" to a ".env" file in the "dispatcher_frontend" folder. Additionally, make sure a service is registered at /settings/services/ and a service range is registered at /settings/ranges/. Also make sure to install the "@react-google-maps/api" package on react in the command line with "npm i -S @react-google-maps/api". We implemented it as follows:
* [Import](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Dispatch.jsx#L4C1-L4C84)
* [Key](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Dispatch.jsx#L8)
* [Map](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Dispatch.jsx#L234-L243)

## Google Places API
The dispatcher front end utilizes the [Google Places API](https://console.cloud.google.com/marketplace/product/google/places-backend.googleapis.com?q=search&referrer=search) to obtain geocoded addresses. As such, when a service provider starts to type in an address, it will show autocomplete options that when selected will be able to communicate the latitude and longitude of the address to the backend. In order to utilize this, the user needs to set up a google cloud project, enable Places API, and add "REACT_APP_GOOGLE_MAPS_API_KEY=<key>" to a ".env" file in the "dispatcher_frontend" folder. Also make sure to install the "@react-google-maps/api" package on react in the command line with "npm i -S @react-google-maps/api". We implemented it as follows:
* [Import](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Dispatch.jsx#L4C1-L4C84)
* [Key](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Dispatch.jsx#L8)
* [Address Autocomplete](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Dispatch.jsx#L173-L175)

## Google Maps API
The driver front end utilizes the [Google Maps API](https://developers.google.com/maps/documentation/ios-sdk/overview) to display the satellite view of the route the driver has to take and their current location on the road. In order to utilize this, the user needs to set up Billing services and GCP project, enable the Maps SDK for IOS and obtain an API key. The [Google Maps for IOS](https://github.com/googlemaps/ios-maps-sdk) package should already be installed when copying this repo. Currently, the app has a MapView Wrapper that takes in the route, which is drawn using the Directions API, the driver location, which is obtained every 10 seconds, and a default zoom value that can be adjusted by user gestures. Here is were we have the [Ride View](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Assigned%20Rides/RideView.swift) and [Map View](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Assigned%20Rides/MapView.swift) which both utilize the Google Maps SDK to display the map and directions. 

## Google Directions API
The driver front end utilizes the [Google Directions API](https://developers.google.com/maps/documentation/directions/overview) to draw out the optimal route for the driver to take to drop off. In order to utilize this, the user needs to set up Billing services and GCP project, enable Google Directions and obtain an API key. The directions currently takes in the current location, which is obtained using the location manager, as well as the pickup/drop off coordinates in a form of a JSON response to the API. When the driver begins a ride, the API is called using the pickup coordinates in the request, and draws a route to be displayed using the Google Maps API. When the driver has arrived at the pickup location and is pushed to pickup the passenger, it efficiently routes to drop-off coordinates. [Here is the Code](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Assigned%20Rides/RideView.swift) and we can see how the JSON payload is being sent to the backend.