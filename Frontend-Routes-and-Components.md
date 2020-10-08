# Component Hierarchy
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component)
    + `Footer`

## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

Unprotected Routes
+ `/`
  + `Splash`
+ `/login`
  + `LoginForm`
+ `/signup`
  + `SignupForm`

Protected Routes
+ `/channel/:id`
  + wildcard :id corresponds to id of current channel being shown
  + `General` channel will be the default shown
    + All other channels will be shown by click and will reside in either `ChannelIndexContainer` or `DirectMessageContainer`
+ modal will be available for logged in users to create a channel or direct message and will route to the new channel id url