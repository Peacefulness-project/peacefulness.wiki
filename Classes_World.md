# World

## Presentation
**World** is the **background of a case**. It is the first object being instantiated and is absolutely necessary. Each other object in the code is registered in world, who activates them during the run.

It has several important roles:
* it has a **dictionary for each different type of objects** in the code. It means that it is the only object who know all the other objects;
* it is responsible for the **general execution of the calculation**, calling methods related to the other objects;
* it **manages the time** during the calculation.

## Creation
The creation of a world is made in several steps. The first step is to create the world itself and give it a name.

    world = World("name_of_the_world")

Then, the path to the directory where results of the run will be found is created.

    world.set_directory("path")
    
Then, the random seed used to generate random numbers is defined.
    
    world.set_random_seed("seed")
    
Last, temporal parameters are defined.

    world.set_time(start_date, length_of_a_round, length_of_the_simulation)

## Programming perspective

## Attributes

### Time management
* `timestep_value` represents the value of one step of simulation in hours.
* `time_limit` is the latest step of the simulation

### Dictionaries
* `catalog` is the attribute where the [[catalog]] is defined firstly. Most objects have a similar entry which derives from this one.
* `natures` is the dictionary containing [[nature]].
* `agents` is the dictionary containing [[agent]].
* `clusters` is the dictionary containing [[cluster]].
* `devices` is the dictionary containing [[device]].
* `dataloggers` is the dictionary containing [[datalogger]].
* `daemons` is the dictionary containing [[daemon]].
* `supervisors` is the dictionary containing [[supervisor]].
* `used_names` is the dictionary containing name used by all the objects.

## Methods
### Construction
**set** is used for objects limited to **one obligatory instantiation**, whereas **register** is used for objects authorized for **multiple instantiations**. When the argument is an object, **world checks** if it is of the expected **type** and if its **name** is not already used.
* `set_catalog` defines the [[catalog]] of world.
* `set_directory` defines the directory in which [[case files|results]] will be written.
* `set_time_manager` defines the parameters for [[time management]] (a start date at the format datetime, the value of a time step in hours and the numbers of steps wanted). It creates also two entries in the catalog: "physical_time", the time in real world and "simulation_time", the number of the current iteration.
* `register_nature` adds a [[nature]] to the natures dictionary.
* `register_agent` adds an [[agent]] to the agents dictionary.
* `register_cluster` adds a [[cluster]] to the clusters dictionary. If cluster is the default grid of its energy, its name is kept in the grids dictionary.
* `register_device` adds a [[device]] to the device dictionary. If it has no defined cluster and if a grid has been defined, it is attached to it.
* `register_datalogger` adds a [[datalogger]] to the dataloggers dictionary.
* `register_daemon` adds a [[daemon]] to the daemons dictionary.
* `register_supervisor`  adds a [[supervisor]] to the supervisors dictionary.

### Initialization
* `agent_generation` can be used to generate multiple agents with the same predefined set of devices. It allows to create a massive quantity of agents and devices with few lines of code. This method is destined to the simulation.
* `check` verifies that the [[time parameters| time management]], the path to a [[results directory|results]] and one [[supervisor]] have been defined.
* `start` is a method which will be probably be changed(or erased). It just call `check` and starts the supervisor.

### Dynamic behavior
* `update_time` corresponds to the operations to be performed during each round before the [[supervision|supervisor]] step. Today, it consists only in incrementing both [[physical and simulation time| time management]].

### Utility
* `save` see [the dedicated page](https://github.com/GAP4HS3/code-one/wiki/save-load-system-(work-in-progress))
* `load` see [the dedicated page](https://github.com/GAP4HS3/code-one/wiki/save-load-system-(work-in-progress))


