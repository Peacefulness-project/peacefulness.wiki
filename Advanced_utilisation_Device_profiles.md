# Profiles of devices

### Simulation of devices
PEACEFULNESS can simulate energy systems. Consequently, it proposes diverse devices, but need profiles of consumption for each.
The choice we made here was to separate profiles in two parts:
- user profiles, which are related to the habits of the agents (like the hour they come back from work or the size of the household)
- usage profiles, which are related to the device itself (like the nature of energy used by the device or its consumption)
The problem we encountered was that the three different types of devices cannot be handled the same way. Therefore, the content of user and usage profiles vary according to the type of the device.

These profiles are written on the same file (usr/DevicesProfiles/"NameOfTheDevice".json)
Then, during the definition of the device, you have to specify the name of each profile.

## User profile
### Non-controllable devices
Below, an example of an user profile:

    "default": {
      "profile": [[6.5, 1], [19, 3]],

      "period": 24,
      "offset": 0,

      "start_time_variation": 1,
      "duration_variation": 0.1
    }

![](https://user-images.githubusercontent.com/45936732/64098772-ff4be400-cd67-11e9-9688-67fa0f0c5dc7.png)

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

![](https://user-images.githubusercontent.com/45936732/64098773-007d1100-cd68-11e9-8920-cc91f37494e8.png)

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
- profile: profile is a list of different usages during a period. The number (here, 19) represents the time elapsed in hours since the beginning of the period;
- period: the length of a typical period for the user in hours. Period MUST be a multiple of the time step you have chosen;
- offset: the delay between the beginning of a period and the beginning of the year (in hours);
- start time variation: this number represents the random variation allowed on the starting time of the device;
- duration variation: this number represents the random variation allowed on the duration of the usage. It is defined as a percentage of the duration.

## Usage profile
### Non-controllable devices
Below, an example of an usage profile:

    "residential_light": {
      "usage_profile": {"LVE": 0.05},

      "consumption_variation": 0.1
    },

The way the usage profile is built for non-controllable devices is the following:
- usage profile: this dictionary gives the energy used (here "LVE") and the **power** (not the **energy**) needed (here, 0.05 kW);
- consumption variation: this number represents the random variation allowed on the consumption of the device.


### Shiftable devices
Below, an example of an usage profile:

    "default": {
      "usage_profile": [[0.8, {"LVE": 0.5}, 1], [0.5, {"LVE": 0.4}, 1]],

      "consumption_variation": 0.1,
      "duration_variation": 0.1
    }

![](https://user-images.githubusercontent.com/45936732/64115140-223dbe80-cd8f-11e9-99b8-9a35f2e7607d.png)

The way the usage profile is built for non-controllable devices is the following:
- usage profile: this dictionary details the energy consumption of a device for one usage. It allows to have different phases for one usage. The first number represents the duration of the phase (here 0.8 and 0.5 hours). The second number represents the energy consumed (here, the 2 "LVE"). Th third number represents the priority of the device (here, the two 1). If priority < 1, it means that the device can be interrupted;
- consumption variation: this number represents the random variation allowed on the consumption of the device;
- duration variation: this number represents the random variation allowed on the duration of the usage. It is defined as a percentage of the duration.

### Adjustable devices
Below, an example of an usage profile:

    "residential_heating": {
      "usage_profile": [[0.5, {"Heat": [15, 18, 20]}], [2, {"Heat": [19, 20, 21]}]],

      "consumption_variation": 0.1,
      "coeff": 1
    }




