| HTTP Method | Example URL | Action |
|------------ | ----------- |--------|
| GET | /api/v1/ | Returns API resource URLs |
| GET | /api/v1/rides/ | Return currently active rides and IDs |
| GET | /api/v1/rides/?driver_id=<driver_id> | Return rides currently assigned to driver with <driver_id> |
| POST | /api/v1/rides/?userid=<userid>&pickup=<pickup_id>&dropoff=<drop_off> | Creates a ride for <userid>, with pickup <pickup_id> and drop-off <drop_off>. Assign this ride to a driver’s itinerary. On success, returns a ride_id to the booked ride, which is then used to access estimated arrival times and booking details |
| GET | /api/v1/rides/<ride_id>/ | Return details for <ride_id>, including ETA and ETD, assigned driver |
| PATCH | /api/v1/rides/<ride_id>/?type=<type_> | Updates a booking with ride_id = <ride_id>; possible options include: update pickup address, update dropoff address, update ride status (BOOKED, DRIVING, CANCELED, COMPLETED) |
| POST | /api/v1/settings/time/?start=<start_>&end=<end_> | POST service times to the backend |
| DELETE | /api/v1/rides/<ride_id>/ | Delete <ride_id> and remove from assigned itinerary |
| POST | /api/v1/settings/vehicles/?range=<range_>&capacity=<capacity_> | Create a new vehicle with capacity = <capacity_> and range = <range_> |
| POST | /api/v1/settings/pickups/ | Create a new pickup location |
| POST | /api/v1/settings/range/?center=<coord>&radius=<radius_> | Create a new pickup range with the center having coordinates <coord_> and radius <radius_>, in miles|
