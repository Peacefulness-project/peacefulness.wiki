### Simulation of devices

PEACEFULNESS can simulate energy systems. Consequently, it proposes diverse devices with already existing profiles of consumption or production.
To each kind of device (like dishwashers, computers, hot water tanks, wind turbines, PV, etc) corresponds a specific class. 

## Profiles
We assume that the usage of devices is periodic. Therefore, the consumption/production profile is reduced to the description of 1 period. Profiles are modeled with one dictionary and one list:
1) The dictionary is dedicated to the priority curb: for each different usage of a device (like a washing cycle for a washing machine), this dictionary describes the value of priority over time.

Here is the example of a dishwasher used twice a day. Its period, which lasts 24 hours, is defined in another part of the code. The following is its user_profile: 

`{ [ 8] : [0/3, 0],`

`[ 9] : [1/3, 0],`

`[10] : [2/3, 0],`

`[11] : [3/3, 0],`

`[20] : [0/3, 1],`

`[21] : [1/3, 1],`

`[22] : [2/3, 1],`

`[23] : [3/3, 1] }`

Here, the key corresponds to the hour of the day. The first float, on the left, is the value of the priority during the current hour. Here, the priority rises linearly, which is our "default" choice. 
The second float, on the right, is the ID of the usage: once an usage has been satisfied, its ID is added into a list called `is_done`. It avoids to complete the need twice (here, to wash twice your dishware).

It gives the following curb:

![](https://github.com/tgronier/fluffy-chainsaw/blob/master/plop.png)


2) The list is dedicated to the energy consumption once the device has started. It contains the energy consumption and the priority. Priority is given here to allow the supervisor to interrupt the device during an usage. 
As long as an usage is running, it is this list which is read and not the `user_profile` dictionary.

A usage profile actually looks like this:

`[ [0.5, 1]`

`[0.5, 1] ]`

Here the number on the left corresponds to the consumption of the device (in kWh) over 1 hour. On the right is given the priority. Here, priority is always of 1, which means that the device can not be interrupted. Moreover, the length of the list gives the duration of the device. Here, it lasts 2 hours.
