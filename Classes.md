# Classes

### Initialization
In PEACEFULNESS, each case is equivalent to a ["world"](https://github.com/GAP4HS3/code-one/wiki/Classes_World), which is an object containing all others. In a world, all the data needed to be shared by different objects are put into a [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog). **Strategys, contracts and devices** are the core classes of PEACEFULNESS. When creating a case, the user has to create the objects in the following order:
* parameters: length of the run, time step, seed used for random generation.
* [agents](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent): agent represent the owner of devices. They bear useful information (bills, energy curtailed, etc) but do nothing during a run. 
* [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator): aggregators represent a gathering of devices of the same energy. They all have their own strategy. 
* [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract): contracts are in charge of modifying the price and the emergency associated to a quantity expressed by a device. They are associated to devices.
* [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes_Daemon): daemons are objects in charge of updating data that can't be updated by other entities. For example, meteorological data is managed by daemons.
* [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes_Datalogger): objects in charge of exporting the results.
* [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device): devices represent equipment consuming or producing (or storing) energy. They are associated to an agent, a aggregator and a contract.
* [natures](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature): each nature corresponds to a kind of energy. Nature do not bear any physical constraints.
* [strategies](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy): object in charge of maintaining the energy balance of the system.

A script corresponding to a run is available [here](https://github.com/GAP4HS3/code-one/wiki/Tutorial_creating-a-case) with detailed explanation.