## Passengers UI/UX
### Passenger UI/UX Flow
<img src="https://github.com/user-attachments/assets/602d36e7-0652-4adb-bfd2-36ae098a5aed">


### Passenger Sign In Page
<img src="https://github.com/user-attachments/assets/60aee172-b6f3-4849-ba00-f30e7d5df580" height="500">

[Sign In Page](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Authentication/Views/SignInView.swift)

Users can sign in through this view using Google OAuth, or continue as a guest. Signing in registers the UUID returned by Google with the backend, which is needed to book rides and retrieve past bookings.

The goal was to make this a simple screen for the user to know exactly what to do next--sign in. Also, we wanted to add our slogan, "Get there safely, every ride, every time" to emphasize the value proposition of our app--safety, reliability, and consistency. 

### Passenger Services Page
<img src="https://github.com/user-attachments/assets/ce25e096-c90b-4f7e-937d-ef75082dac9b" height="500">

[Services Page](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/RideServices/Views/RideServicesView.swift)

Users can view all available services set up by this agency, including their service times and cost. Tapping on a service widget brings up the ride request view for that particular service.

We made this screen the first screen so that users know they have to pick a service in order to book a ride. It streamlines the process of requesting a ride. We also standardized the format of each service card so it enhances readability. 

### Passenger Ride
<img src="https://github.com/user-attachments/assets/06ee7bdd-5160-4b6a-8a45-caab7ee6a6b0" height="500">

[Ride Request Page](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/RideRequest/Views/RideRequestView.swift)

Users can book ride requests in this view by inputting their pickup and drop-off location, and confirming. Upon booking a ride, the app sends the request to the backend and users can view them in their bookings tab.

Since there's a discrete set of possible pickup points, it's a better UX to make it a dropdown rather than selecting on the map. This should reduce the average ride booking time from 34 seconds, as observed in our usability tests, to a faster and more efficient experience.

### Passenger Bookings Page
<img src="https://github.com/user-attachments/assets/b558c0eb-e514-470a-a993-4331d5f18285" height="500">

[Bookings View](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Bookings/Views/BookingsView.swift)

Users can view previous bookings in this page, including estimated pickup, drop-off time, locations, and status.

We also made it so the bottom bar is labeled instead of only the icon since we found that during our usability tests, 43% of users could not locate the bookings tab due to the icon being unclear. 

### Passenger Ride Status Page
<img width="181" alt="image" src="https://github.com/user-attachments/assets/9b112c18-f469-4edd-81c9-ebbe8c01329a">

[Ride Status Page](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Bookings/Views/RideStatusView.swift)

Users can view the status for a ride on this page, including estimated pickup and drop-off time, and track their vehicle in real time.

### Passenger Account page
<img src="https://github.com/user-attachments/assets/a1951db6-fa58-41c8-81e0-64a921dc23fe" height="500">

[Account Page](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Account/Views/AccountView.swift)

Users can sign out and view their account information as well as navigate to the support chatbot.

### Passenger Chatbot Page
<img src="https://github.com/user-attachments/assets/1d95db96-fa6b-4644-bbeb-5bc06c8816b6" height="500">

[Chatbot](https://github.com/alportoricensis/Safe/blob/main/passenger_frontend/passenger_frontend/Features/Account/Views/ChatbotView.swift)

Users can ask the support chatbot queries about general navigation and questions about the app (booking rides, viewing information, etc)

##  Driver UI/UX
### Driver UI/UX Flow 
![](https://github.com/alportoricensis/Safe/blob/main/Wiki%20Images/Screenshot%202024-12-09%20at%2012.00.23%E2%80%AFAM.png)

### Driver Sign-in Page

Github Links: [Sign in Page](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/LoginView.swift)  
<br/>
On this page, the user(driver) signs in using the username and password as well as with the VehicleID. This sends a request to the backend to authenticate the user, and mark the VehicleID as active. Upon successful authentication the app begins the process of periodically sending the driver's current location to the backend to help track the driver.\
<img src="https://github.com/alportoricensis/Safe/blob/main/Wiki%20Images/Screenshot%202024-11-10%20at%2011.21.38%E2%80%AFPM.png" alt="Alt text" height="500">
<br/>

### Driver Menu View
Navigate to Assigned Rides or Ride Statistics
Github Links:
* [Menu View](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/MenuView.swift)
Currently, only the two buttons are implemented, Ride Statistics and Assigned Rides, but other options are clickable and there are templates if one wants to build on top of them.
Before we had the landing page be the assigned rides view, but we wanted to isolate ride statistics and that page, leading us to implement a menu view
<img src="https://github.com/alportoricensis/Safe/blob/main/Wiki%20Images/Simulator%20Screenshot%20-%20iPhone%2016%20Pro%20-%202024-12-09%20at%2000.02.02.png" alt="Alt text" height="500">
<br/>


### Driver Assigned Rides Page 
Seeing Assigned Rides
Github Links:
* [Assigned Rides](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/ContentView.swift)
* [View Current Rides](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/CurrRidesView.swift)
* [Ride List](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/RideList.swift)

* Two tabs showing current rides and completed rides
* Logout button for the driver to log out their vehicle
* Each ride has the pickup location, drop-off location, and passenger name
*Pickup button that will give driver directions to passenger

<img src="https://github.com/alportoricensis/Safe/blob/main/Wiki%20Images/Simulator%20Screenshot%20-%20iPhone%2016%20Pro%20-%202024-12-09%20at%2000.02.24.png" alt="View Rides" height="500">
</br>

In the initial design, we had a button called directions which was supposed to initiate the pick-up process. This proved to be confusing for some users so to we changed the button to "Pickup" to better communicate the purpose of the button. The selected tab has bold text and a yellow underline to let the user know which tab they are on. 
</br>
### Driver Stats
<img src ="https://github.com/alportoricensis/Safe/blob/main/Wiki%20Images/Simulator%20Screenshot%20-%20iPhone%2016%20-%202024-12-09%20at%2016.28.16.png" alt="Driver stats" height="500">

Github Links:
* [Ride Stats View](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Ride%20History/RideHistoryView.swift)
* [Todays stats](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Ride%20History/TodaysRides.swift)
* [Previous Shifts](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Ride%20History/PreviousStats.swift)

Displays the shift stats for a driver. Can toggle between the current days shifts or the previous week stats. Driver can see the date, miles driven, and passengers taken for each day. Tabs are labeled current and previous week to improve understandability of the UI. The goal of this screen is for the driver to view stats for the current day and the previous week.
</br>

### Drive Navigation
<img src ="https://github.com/alportoricensis/Safe/blob/main/Wiki%20Images/Simulator%20Screenshot%20-%20iPhone%2016%20Pro%20-%202024-12-09%20at%2000.02.39.png" height="500">

Github Links:
* [Googles Map](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Assigned%20Rides/MapView.swift)
* [Picking/Dropoff](https://github.com/alportoricensis/Safe/blob/main/driver_frontend/driver_frontend/Assigned%20Rides/RideView.swift)

Driver gets directions to go to the passenger using google maps navigation. The text of the button effectively explains what the button does improving the user's experience. The highlighted blue line provide the route the driver should take to get to the passenger. This is an easy to understand UI

## Dispatcher UI/UX

### Dispatcher UI/UX Flow
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/flow.png)

### Dispatcher Home Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/home.png)
Github Link: [Home](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Home.jsx)
* Logged in Username
* List of Services (with links to dispatch view)
<br />
Users had trouble understanding the icons and which page they navigated to so we added text underneath each icon so that users understand which service they lead to.

### Dispatcher Dispatch Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/dispatch.png)
Github Link: [Dispatch](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Dispatch.jsx)
* Form for creating a booking
* View active rides (option to cancel)
* View active vehicles
* View map with active vehicles (centered on service center)

### Dispatcher FAQ Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/faq.png)
Github Link: [FAQ](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/FAQ.jsx)
* Form for adding a frequently asked question (and answer)
* View existing frequently asked questions (and answers)
<br />
We added an FAQ page in order to allow the service provider to change and view frequently asked questions as opposed to hard-coding them into the backend.

### Dispatcher Settings Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/settings.png)
Github Link: [Settings](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Settings.jsx)
* Settings options (with links)

### Dispatcher Services Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/services.png)
Github Link: [Services](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Services.jsx)
* Form for adding a service
* View existing services

### Dispatcher Service Ranges Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/ranges.png)
Github Link: [Ranges](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Ranges.jsx)
* Form for adding a service range
* View existing service ranges

### Dispatcher Service Locations Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/locations.png)
Github Link: [Locations](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Locations.jsx)
* Form for adding a service location
* View existing service locations

### Dispatcher Service Times Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/times.png)
Github Link: [Times](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Times.jsx)
* Form for updating a service time
* View existing service times

### Dispatcher Register Vehicles Screen
![](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/UI%20Images/vehicles.png)
Github Link: [Vehicles](https://github.com/alportoricensis/Safe/blob/main/dispatcher_frontend/src/Components/Pages/Vehicles.jsx)
* Form for registering a vehicle
* View existing registered vehicles
<br/>
Users had trouble registering a vehicle as the button indicated that it would add a driver. We changed the button text and the form title to let users know that it controls adding the vehicle.
