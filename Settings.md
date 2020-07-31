# Settings

## The path to the results
The path to the results is the directory where the results will be written.\
In this directory, each run will create a directory named after the current date "Case_year_month_day_hour_minute_second".\
In this former, two directories are created: "inputs" and "outputs".\
In the input directory, an [image](https://github.com/GAP4HS3/code-one/wiki/) of the run can be found.\
In the output directory, data exported by [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes_Datalogger) and [graphs](https://github.com/GAP4HS3/code-one/wiki/Graphs) can be found.

## the random seed
The random seed is a string or an integer used to set the functions generating random numbers. This seed is used to be sure that these functions are consistent from one round to another. In particular, such numbers are used during the generation of [devices]().

## Time Management
[World](https://github.com/GAP4HS3/code-one/wiki/Classes_World) is in charge of time management. 

### Time step
The time step used during the simulation is user-defined but it must be an integer. A time step of 1 corresponds to 1 hour.
In the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog), the current time step is given by the entry "simulation_time".

### Start date and real time
World knows also the time of the real world. There is a entry in the catalog, "physical_time", which is a [datetime](https://docs.python.org/2/library/datetime.html) python object. It allows to recover the hour of the day or the month in the year, which are important parameters regarding energy production or consumption.



