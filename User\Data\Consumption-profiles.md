# Simulation of devices


PEACEFULNESS can simulate energy systems. Consequently, it proposes diverse devices, but need profiles of consumption for each.
The choice we made here was to separate profiles in two parts:
- user profiles, which are related to the habits of the agents (like the hour they come back from work or the size of the household)
- usage profiles, which are related to the device itself (like the nature of energy used by the device or its consumption)
The problem we encountered was that the three different types of devices cannot be handled the same way. Therefore, the content of user and usage profiles vary according to the type of the device.

These profiles are written on the same file (usr/DevicesProfiles/"NameOfTheDevice".json)
Then, during the definition of the device, you have to specify the name of each profile.

## User profile
Below, an example of an user profile:

    "default": {
      "profile": [[19, 3]],

      "period": 24,
      "offset": 0,

      "start_time_variation": 0,
      "duration_variation": 0.1
    }

There are parameters in common for all devices:
- period: the length of a typical period for the user in hours
- offset: the delay between the beginning of a period and the beginning of the year (in hours)
- start time variation: 
- duration variation: 

### Non-controllable devices

### Shiftable devices

### Adjustable devices


## Usage profile
### Non-controllable devices

### Shiftable devices

### Adjustable devices
