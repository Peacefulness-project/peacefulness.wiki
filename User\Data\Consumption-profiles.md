# Simulation of devices


PEACEFULNESS can simulate energy systems. Consequently, it proposes diverse devices, but need profiles of consumption for each.
The choice we made here was to separate profiles in two parts:
- user profiles, which are related to the habits of the agents (like the hour they come back from work or the size of the household)
- usage profiles, which are related to the device itself (like the nature of energy used by the device or its consumption)
The problem we encountered was that the three different types of devices cannot be handled the same way. Therefore, the content of user and usage profiles vary according to the type of the device.

These profiles are written on the same file (usr/DevicesProfiles/"NameOfTheDevice".json)
Then, during the definition of the device, you have to specify the name of each profile.

## User profile

There are parameters in common for all devices:
- period: the length of a typical period for the user in hours. Period MUST be a multiple of the time step you have chosen
- offset: the delay between the beginning of a period and the beginning of the year (in hours)
- start time variation: this number represents the random variation allowed on the starting time of the device

### Non-controllable devices
Below, an example of an user profile:

    "default": {
      "profile": [[6.5, 1], [19, 3]],

      "period": 24,
      "offset": 0,

      "start_time_variation": 1,
      "duration_variation": 0.1
    }

The way the user profile is built for non-controllable devices is the following:
- the name of the profile, which is used then as an argument during the creation of a device (here, "default");
- profile: profile is a list of different usages during a period. The first number for each utilization (here, 6.5 and 19) represents the moment in the period when the device is on. The second (here, 1 and 3) represents its duration (in hours);
- period: the length of a typical period for the user in hours. Period MUST be a multiple of the time step you have chosen;
- offset: the delay between the beginning of a period and the beginning of the year (in hours);
- start time variation: this number represents the random variation allowed on the starting time of the device. It is defined as a maximum delay in hours compared to the initial starting hour;
- duration variation: this number represents the random variation allowed on the duration of the usage. It is defined as a percentage of the duration.

### Shiftable devices
Below, an example of an user profile:

    "family": {
      "profile": [[8.5, 0], [17, 1], [17.001, 0]],

      "period": 24,
      "offset": 0,

      "start_time_variation": 0
    }

The way the user profile is built for shiftable devices is the following:
- the name of the profile, which is used then as an argument during the creation of a device (here, "default");
- profile: profile is a list of different usages during a period. The first number (here, 8.5, 11 and 11.001) represents the moment in the period. The second number (here 0, 1 and 0) represents the 
- period: the length of a typical period for the user in hours. Period MUST be a multiple of the time step you have chosen
- offset: the delay between the beginning of a period and the beginning of the year (in hours)
- start time variation: this number represents the random variation allowed on the starting time of the device


### Adjustable devices
Below, an example of an user profile:

    "default": {
      "profile": [19],

      "period": 24,
      "offset": -4,

      "start_time_variation": 1.5,
      "duration_variation": 0.1
    }

The way the user profile is built for adjustable devices is the following:
- the name of the profile, which is used then as an argument during the creation of a device (here, "default");
- profile: profile is a list of different usages during a period.
- period: the length of a typical period for the user in hours. Period MUST be a multiple of the time step you have chosen
- offset: the delay between the beginning of a period and the beginning of the year (in hours)
- start time variation: this number represents the random variation allowed on the starting time of the device

## Usage profile
### Non-controllable devices
Below, an example of an user profile:

    "residential_light": {
      "usage_profile": {"LVE": 0.1},
      "consumption_variation": 0.1
    },


### Shiftable devices
Below, an example of an user profile:

    "default": {
      "usage_profile": [[0.8, {"LVE": 0.5}, 1], [0.5, {"LVE": 0.4}, 1]],
      "consumption_variation": 0.1,
      "duration_variation": 0.1

    }

### Adjustable devices
