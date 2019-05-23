### Time Management
World is in charge of time management. 

## Time step
The time step used during the simulation is user-defined but it must be an integer. A time step of 1 corresponds to 1 hour.
In the catalog, the current time step is given by the entry "simulation_time".

## Start date and real time
World knows also the time of the real world. There is a entry in the catalog, "physical_time", which is a datetime python object. It allows to recover the hour of the day or the month in the year, which are important parameters regarding energy production or consumption.