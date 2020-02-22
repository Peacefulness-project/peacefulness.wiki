# Classes

### Initialization
In PEACEFULNESS, each case is equivalent to a ["world"](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld), which is an object containing all others. During the initialization phase, the user has to create the objects in the following order:
* parameters: length of the run, time step, seed used for random generation.
* [supervisors](https://github.com/GAP4HS3/code-one/wiki/Classes\Supervisor): object in charge of maintaining the energy balance of the system
* [natures](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent):
* clusters:
* contracts: 
* agents:
* devices: 
* daemons:
* dataloggers: objects in charge of exporting the results.

An example of how a code is built is available [here](https://github.com/GAP4HS3/code-one/wiki/Tutorial-to-create-a-case).

- the modelling of the system: the [natures](https://github.com/GAP4HS3/code-one/wiki/Classes%5CNature); the [devices](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDevice); the [agents](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent) and the [clusters](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCluster)
- administrative tools: [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDatalogger) and [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDaemon)

Devices, being the objects delivering or receiving energy, are the key elements of the description of the system: to each device is affected an agent (its owner) and different natures of energy linked to relevant clusters.