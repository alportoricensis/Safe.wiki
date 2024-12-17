# Story Map
![](https://github.com/alportoricensis/Safe/blob/main/AgencyStorymap%231.png)
![](https://github.com/alportoricensis/Safe/blob/main/AgencyStorymap%232.png)
![](https://github.com/alportoricensis/Safe/blob/main/DriverStorymap%231.png)
![](https://github.com/alportoricensis/Safe/blob/main/PassengerStorymap%231.png)
![](https://github.com/alportoricensis/Safe/blob/main/PassengerStorymap%232.png)

# Engine Architecture
![Engine Architecture for Safe!](https://github.com/alportoricensis/Safe/blob/main/EECS441_Engine_Architecture.png)
We opted for this engine architecture to divide the project into stand-alone parts that could be developed and tested semi-independently. Because the backend coordinates assignments, all of the logic for vehicle tracking and bookings rides can stay in a single place, rather than have different sources of truth in each frontend. Furthermore, we opted to include the dispatcher view to provide agencies with an easy-to-use method of setting up services, which would be out of place on a mobile application. This architecture would also allow agencies to customize the app to their needs; for example, with the booking ride feature on the agency web app, an agency could technically opt to not use the passenger and driver mobile apps to coordinate their services.

## Agency Web Application
The agency web application is the main view micro-transit agencies use to set up a service, monitor assignments, and retrieve service usage statistics. The application has the following routes:
* /dispatch/ - Displays active rides, itineraries, and vehicle locations
* /faq/ - View/update frequently asked questions
* /settings/services/ - View/update services
* /settings/ranges/ - View/update service ranges
* /settings/locations/ - View/update service pick-up locations
* /settings/times/ - View/update service times
* /settings/vehicles/ - View/update registered vehicles
<br/>
All pages were written using JSX with react.

## Passenger Mobile App
The passenger mobile app is an iOS app written with Swift, and provides an interface for passengers to book rides with micro-transit agencies. The passenger app interfaces with the backend, making HTTP calls to book rides, cancel rides, retrieve services available, and retrieve prior bookings from the passenger.

The core data model revolves around ride bookings and services in a ride-sharing application. The Booking model, defined in [Booking.swift](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Bookings/Models/Booking.swift), represents a ride request with properties for pickup/dropoff coordinates, timestamps, and status. It implements Codable for JSON serialization and uses custom CodingKeys to map between Swift properties and API response fields:
```swift 
struct Booking: Identifiable, Codable {
    let id: Int
    let pickupLat: Double
    let pickupLong: Double
    let dropoffLat: Double
    let dropoffLong: Double
    let status: String
    // etc
}
```

The Service model represents available ride services with properties for provider name, cost, and operating hours. It's defined in [Service.swift](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/RideServices/Models/Service.swift)

The application uses several view models as "engines" to manage business logic and data flow. The [RideRequestViewModel](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/RideRequest/ViewModels/RideRequestViewModel.swift) handles creating new ride requests, managing pickup locations, and communicating with the backend API. The [ChatbotViewModel](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Account/ViewModels/ChatbotViewModel.swift) manages the chat interface for customer support, maintaining message history and handling API communication.

For real-time ride tracking, the [RideStatusViewModel](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Bookings/ViewModels/RideStatusViewModel.swift) polls the server for updates on active rides and manages the driver's itinerary.

Authentication is handled by the [AuthViewModel](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Authentication/ViewModels/AuthViewModel.swift) which supports both Google Sign-In and guest access. It maintains the user's authentication state and session information:

```swift
class AuthViewModel: ObservableObject {
    @Published var user: User?
    @Published var isAuthenticated = false
    @Published var error: Error?
```
Location services are managed by the [LocationManager](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Core/Navigation/LocationManager.swift) class, which wraps CoreLocation functionality to track user position and handle location permissions. This is used throughout the app for ride requests and location-based features.
The models and engines work together to create a cohesive system. For example, when a user requests a ride, the RideRequestViewModel creates a booking using the Service model's details, the user's location from LocationManager, and the authentication state from AuthViewModel. Once created, the RideStatusViewModel takes over to provide real-time updates on the ride's progress.


## Driver Mobile App
The driver mobile app is an iOS app written with Swift, and provides an interface for drivers of an agency to receive and service ride requests. The driver app interfaces with the backend, making HTTP calls to retrieve itineraries. The driver app also interfaces with Google Maps to retrieve navigation directions.

For the ride service functionality we have a model described in [DriverRides.swift](https://github.com/alportoricensis/Safe/blob/e3e6807acea72af3241e9c705b114fac59b32f64/driver_frontend/driver_frontend/Assigned%20Rides/DriverRides.swift#L12C1-L23C1). This model includes information about the pickup and dropoff locations as well as the passenger name and the status of the request. The api call is made in the [getRides function](https://github.com/alportoricensis/Safe/blob/e3e6807acea72af3241e9c705b114fac59b32f64/driver_frontend/driver_frontend/Assigned%20Rides/RideStore.swift#L20C5-L105C6) where we populate each of the fields of this struct for the driver to view his assigned rides requests. 

Location services are managed by LocationManager class which is used to handle user permissions for accessing location and periodically updating the driver location to the dispatch to assign us driver requests. As soon as a driver logs in the app will begin [sending their location](https://github.com/alportoricensis/Safe/blob/e3e6807acea72af3241e9c705b114fac59b32f64/driver_frontend/driver_frontend/Login/LoginView.swift#L60C5-L127C1). Using the location, dispatch will begin assigning us rides. 

For navigation, the frontend uses a [wrapper model](https://github.com/alportoricensis/Safe/blob/9e9596662af2ebe7d596a53ea570cad11df80508/driver_frontend/driver_frontend/Assigned%20Rides/MapView.swift#L4C1-L34C2) that makes use of the Google IOS Map's SDK and wraps the GMSMapView into a Swift UI struct. This allows the app to integrate Google Maps into the services which is used to display the driver location, track the route using GMSPolyline and allowing dynamic changing of the camera view by the [RideView model](https://github.com/alportoricensis/Safe/blob/9e9596662af2ebe7d596a53ea570cad11df80508/driver_frontend/driver_frontend/Assigned%20Rides/RideView.swift#L18C5-L52C1). The driver is able to use this to navigate to the passenger. 

## Backend API
The backend API is the heart of the Safe! platform, coordinating passenger bookings across all three front-end views. The backend API is written using Python with routing handled by Flask, and also serves the webpages from the agency view. The API's routes are specified in  [APIs and Controller section.](https://github.com/alportoricensis/Safe/wiki/APIs-and-Controller). The backend API connects to a relational database that stores passenger bookings, vehicles, and users. The backend API also maintains configuration files for specific usage constraints for a service (such as ranges and time slots). The API runs 24/7, and allows bookings based on service times. We opted to use Flask as the web system's class at The University of Michigan is taught in Flask, giving us prior experience, and its ease of setting up. Furthermore, we opted to use Google Route Optimization due to its ease-of-integration with Python given the client library Google provides, simplifying querying the API in a code-readable format instead of HTTP requests. Google also provided enough credits for new users to allow us to develop without incurring charges.