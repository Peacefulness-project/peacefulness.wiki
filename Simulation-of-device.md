### Simulation of devices

PEACEFULNESS can simulate energy systems. Consequently, it proposes diverse devices with already existing profiles of consumption or production.
To each kind of device (like dishwashers, computers, hot water tanks, wind turbines, PV, etc) corresponds a specific class. 

## Profiles
We assume that the usage of devices is periodic. Therefore, the consumption/production profile is reduced to the description of 1 period. Profiles are modeled with two dictionaries:
1) One dedicated to the priority curb: for each different usage of a device (like a washing cycle for a washing machine), this dictionary describes the value of priority over time.
As an example:
`self._user_profile[ 8] = [0/3, 0]
self._user_profile[ 9] = [0/3, 0]
self._user_profile[10] = [0/3, 0]
self._user_profile[11] = [0/3, 0]`


2) Another dedicated to the energy consumption once it is used 