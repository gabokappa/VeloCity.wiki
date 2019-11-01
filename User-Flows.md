# Basic Flows
## Basic Flow 1 - First-time user
* Login Page: User Registers
* Login Page: User Logs in
* Menu Page: User Selects to Authorise Strava
* Strava Page: User Clicks Authorise
* Menu Page:  User Clicks to add bike
* Add Bike Page: User Adds Bike details (or imports from Strava)
* Menu Page: User selects to view bikes

## Basic Flow 2 - Registered user
* Login Page: User Logs in
* Menu Page: User selects to view bikes
* Bike Page: User selects to add components
* Components Page: User adds components for the bike
* Components added to components table with current bike mileage

# Alternative Flows
## Alternate Flow 1 - Update Milage
* Login Page: User Logs in
* Menu Page: User selects to refresh Milage
* Strava Controller checks the user is authenticated
* Strava Controller checks auth token is valid
IF not valid: Strava Controller uses refresh token to get the new auth token
* Strava Controller calls Strava for each bike to get milage
* Strava Controller updated Database with new milage
* Menu Page: User Clicks to view bikes

## Alternate Flow 2 - Delete/Update component
* Login Page: User Logs in
* Menu Page: User selects to view bikes
* Bike Page: User selects to view components
* Components Page: User deleted or updates component

## Alternate Flow 3 - Delete/Update Bike
* Login Page: User Logs in
* Menu Page: User selects to view bikes
* Bike Page: User deleted or updates bike

## Alternate Flow 4 - View YouTube Videos
* Login Page: User Logs in
* Menu Page: User selects to view bikes
* Bike Page: User selects to view components
* Components Page: For worn-out components, use selects to view videos on how to check/replace
* YouTube Page: Opens in another window

## Alternate Flow 5 - Adding pictures
* Login Page: User Logs in
* Menu Page: User selects to view bikes
* Bike Page: User adds own photo of the bike

## Alternate Flow 6 - Batch
* Overnight batch updates bike milage
* Overnight batch checks for components reaching estimated milage
* Overnight batch sends email to the user
