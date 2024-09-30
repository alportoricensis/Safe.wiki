# Story Map
![](https://github.com/alportoricensis/Safe/blob/main/Final%20Story%20Map%20and%20Engine%20Architecture.png)
![](https://github.com/alportoricensis/Safe/blob/main/Final%20Story%20Map%20and%20Engine%20Architecture-4.png)
![](https://github.com/alportoricensis/Safe/blob/main/Final%20Story%20Map%20and%20Engine%20Architecture-3.png)
![](https://github.com/alportoricensis/Safe/blob/main/Final%20Story%20Map%20and%20Engine%20Architecture-2.png)

# Engine Architecture
![Engine Architecture for Safe!](https://github.com/alportoricensis/Safe/blob/main/EECS441_Engine_Architecture.png)

## Agency Web Application
The agency web application is the main view micro-transit agencies use to set up a service, monitor assignments, and retrieve service usage statistics. The application has the following routes:
* /service/dispatch/ - Main view for dispatching written using JavaScript with the React framework. This is a client-side dynamic webpage that displays active rides, itineraries, and vehicle locations, through API calls to the backend.
* /service/settings/ - Settings page for agency service constraints (such as registering vehicles and service range). This is a static webpage that provides an interface to the API.
* /login/ - Login page for providers
The agency web application is primarily written using HTML/CSS and JavaScript.

## Passenger Mobile App
The passenger mobile app is an iOS app written with Swift, and provides an interface for passengers to book rides with micro-transit agencies. The passenger app interfaces with the backend, making HTTP calls to book rides, cancel rides, retrieve services available, and retrieve prior bookings from the passenger.

## Driver Mobile App
The driver mobile app is an iOS app written with Swift, and provides an interface for drivers of an agency to receive and service ride requests. The driver app interfaces with the backend, making HTTP calls to retrieve itineraries. The driver app also interfaces with Google Maps to retrieve navigation directions.

## Backend API
The backend API is the heart of the Safe! platform, coordinating passenger bookings across all three front-end views. The backend API is written using Python with routing handled by Flask, and also serves the webpages from the agency view. The API's routes are specified in  [APIs and Controller section.](https://github.com/alportoricensis/Safe/wiki/APIs-and-Controller). The backend API connects to a relational database that stores passenger bookings, vehicles, and users. The backend API also maintains configuration files for specific usage constraints for a service (such as ranges and time slots). The API runs 24/7, and allows bookings based on service times. 