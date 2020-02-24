# Classes

### Initialization
In PEACEFULNESS, each case is equivalent to a ["world"](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld), which is an object containing all others. In a world, all the data needed to be shared by different objects are put into a [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCatalog). **Supervisors, contracts and devices** are the core classes of PEACEFULNESS. When creating a case, the user has to create the objects in the following order:
* parameters: length of the run, time step, seed used for random generation.
* [supervisors](https://github.com/GAP4HS3/code-one/wiki/Classes\Supervisor): object in charge of maintaining the energy balance of the system.
* [natures](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent): each nature corresponds to a kind of energy. Nature do not bear any physical constraints.
* [clusters](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCluster): clusters represent a gathering of devices of the same energy. They all have their own supervisor. 
* [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes%5CContract): contracts are in charge of modifying the price and the emergency associated to a quantity expressed by a device. They are associated to devices.
* [agents](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent): agent represent the owner of devices. They bear useful information (bills, energy curtailed, etc) but do nothing during a run. 
* [devices](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDevice): devices represent equipment consuming or producing (or storing) energy. They are associated to an agent, a cluster and a contract.
* [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDaemon): daemons are objects in charge of updating data that can't be updated by other entities. For example, meteorological data is managed by daemons.
* [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDatalogger): objects in charge of exporting the results.

A script corresponding to a run is available [here](https://github.com/GAP4HS3/code-one/wiki/Tutorial-to-create-a-case) with detailed explanation.