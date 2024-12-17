# Safe! Micro-Transit Platform
## About Safe!
Safe! is an open-source platform for micro-transit providers. Safe! was created to provide non-profit
micro-transit providers (such as universities, airports, and hospitals) with a free option for providing
service. Safe!'s backend was written using Python & Flask, with an agency frontend written in React and 
passenger/driver applications written in Swift for iOS.

## Setting up Safe!
#### Running the Backend API
The following instructions borrow heavily from the [Flask tutorial from EECS 485](https://eecs485staff.github.io/p2-insta485-serverside/setup_flask.html). 
First, clone the github repository containing the backend application using: \
```git clone https://github.com/alportoricensis/Safe.git``` \
This will clone the github repository into your current folder. Safe's backend code is under ```/Safe/Safe_backend```. \
Run ```cd /Safe/Safe_backend``` to navigate to the proper directory.
Because Safe!'s backend is written using Flask,
you will need to setup a Python virtual environment to be able to run it. Assuming python3 is installed
locally, run the following command to create a virtual environment: \
```python3 -m venv env/``` \
You should see a directory called env/ within your current workspace. Run \
```source env/bin/activate``` \
to activate the virtual environment. You should see a (env) to the left of your command line. We now need
to install the packages Safe!'s backend uses to run, which are specified in the ```requirements.txt```
downloaded with the backend. To do this, run: \
```pip install -r requirements.txt``` \
```pip install -e .``` \
Everything needed to run the backend has now been installed! To run the backend, run: \
```flask --app safe_backend --debug run --host 0.0.0.0 --port 8000``` \
You should see a message saying ```* Serving Flask app 'safe_backend'```, confirming the backend is
running. Note that this is **not a production server**, but rather a development server.

#### Installing Postgres
Safe! uses a database to store locations, vehicles, users, and ride requests. The following section provides
instructions for configuring a local database using Postgres. Note that, depending on the size of your machine,
this is likely not ideal. Rather than use a Postgres database, we recommend cloud stores such as the ones AWS,
Oracle, or Azure provide.
<details>
<summary>Installing Postgres on MAC</summary>
<br>
  To install Postgres on a macOS environment, run the following command: <br>
  ```brew install postgresql``` <br>
  ```brew services start postgresql``` <br>
  This will download postgres and start up a Postgres server locally.
</details>
<details>
<summary>Installing Postgres on Linux</summary>
<br>
  To install Postgres on a Linux environment, run the following command: <br>
  ```sudo apt install postgresql``` <br>
</details>

After you've installed and run Postgres, Safe! requires you do two things: 1) configure a user for the
database, and 2) create a database which Safe! will populate with tables when it first runs. To do so: <br>
  ```sudo -u postgres psql``` <br>
  ```CREATE USER safe WITH PASSWORD '<YOUR_PASSWORD_HERE>;```  <br>
  ```CREATE DATABASE safe_backend WITH PASSWORD;``` <br>
The password types in <YOUR_PASSWORD_HERE> needs to be added to calls to psycopg2 within the backend. You
may also leave the password field blank for no password.

#### Google Cloud & Route Optimization
One final detail needed to run the backend is that the backend uses [Google's Route Optimization API](https://console.cloud.google.com/apis/library/routeoptimization.googleapis.com?project=eecs-441-safe)
to obtain optimal assignments for vehicles. **This is not free**, but Google provides $200 of credits per
month, which is enough for most smaller agencies. Because of this, running the backend requires two more things.
For one, [follow Google's instructions to create a cloud project](https://developers.google.com/workspace/guides/create-project).
This will be used to manage billing details for the Route Optimization API. Give your project a descriptive name,
which will be added to the API later on. After creating the project, activate the Route Optimization API.
Now, we need to configure the Google credentials locally. You may need to [install Google cloud's CLI](https://cloud.google.com/sdk/docs/install).
After doing this, run: \
```gcloud auth login``` \
this will prompt you to login to Google. Use the same account that was used to create the project earlier.
After successfully logging in, your credentials will be stored locally. Lastly, in Line 129 of ```safe_backend/api/vehicles.py```,
change the request.parent string to match the name you gave to your project before. For example: \
```request.parent = "projects/<your_project_name>"``` \
To run Safe! in a proper production server for your agency, you can follow the instructions for [deploying a Flask app
on AWS](https://eecs485staff.github.io/p2-insta485-serverside/setup_aws.html) from EECS 485. \
While developing Safe, we used an Amazon Web Services Lightsail instance. For instructions on setting up \
a production Flask app with Lightsail, you can follow [these instructions](https://aws.amazon.com/tutorials/serve-a-flask-app/).
That should be everything needed to run the backend!

### Running the Dispatcher Frontend
To run the agency web application simply navigate to the "dispatcher_frontend" folder and run the following command: "npm run start". This will host the dispatcher frontend on a localhost server and provide a connection to the backend server.

If the maps fail to load, you will need to add a ".env" file to the "dispatcher_frontend" folder that contains the following: "REACT_APP_GOOGLE_MAPS_API_KEY=<key>". This key can be obtained by creating a new google cloud project and enabling the [Places API](https://console.cloud.google.com/marketplace/product/google/places-backend.googleapis.com?q=search&referrer=search) and the [Maps Javascript API](https://console.cloud.google.com/marketplace/product/google/maps-backend.googleapis.com?q=search&referrer=search). The Places API will allow for geocoding of addresses while the Maps Javascript API will provide embedded maps.

### Running the Driver Frontend
Open the driver_frontend project folder from the repository that you cloned in the previous step in Xcode. In the project settings Navigate to Info, expand Configurations, and check that the Secrets.xcconfig file from the driver_frontend/utils directory is set for the Debug and Release. Use this [screenshot](https://github.com/alportoricensis/Safe/blob/main/Wiki%20Images/Screenshot%202024-12-16%20at%207.10.40%E2%80%AFPM.png) for reference. Ensure that this file has the "GOOGLE_API_KEY" set to the "REACT_APP_GOOGLE_MAPS_API_KEY" from the "Running the Dispatcher Frontend" section. Once this configuration is properly set you are able to run this app on an IOS device that is running on at least IOS 17.

### Running the Passenger App
Go to the passenger_frontend folder and open the project in Xcode. Follow the steps [here](https://developers.google.com/identity/sign-in/ios/start-integrating#swift-package-manager) to setup Google Sign in for iOS. The steps include installing Google SignIn SDK for iOS and creating and setting OAuth client ID. Make sure all the urls for APIs which are in ViewModel folders have the correct url to your backend. Then simply run the app on any iOS device running between iOS 17 and 18. You may have to trust the developer in your settings page. Follow the instructions in the dialog if that appears. 

