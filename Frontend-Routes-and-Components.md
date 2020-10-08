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
+ `/workspace`
  + `General` channel will be the default shown
    + All other channels will be shown by click and will reside in either `ChannelIndexContainer` or `DirectMessageContainer`
+ `/channels/new`
  + Will render `ChannelFormContainer`
+ `/directmessages/new`
  + Will render `DirectMessageFormContainer`