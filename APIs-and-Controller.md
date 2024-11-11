# API Routes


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

## Chatbot Routes
These routes are used by the passenger view to generate automated chatbot responses.

### /api/v1/chat/, methods = POST
This route communicates a passenger's message to the chatbot and returns an automated response. Requires the following to be present in the request:
`{
    "messages": list of strings
}`
