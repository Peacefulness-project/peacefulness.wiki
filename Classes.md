# Classes

### Initialization
In PEACEFULNESS, each case is equivalent to a ["world"](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld), which is the object containing all others. During the initialization phase, the user has to add in a predefined order the different elements needed. There are three main kinds of elements:
- the parameters of the case: the chosen time step and start date; the path in which results will be exported and the seed used for random number generation
- the modelling of the system: the [natures](https://github.com/GAP4HS3/code-one/wiki/Classes%5CNature); the [devices](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDevice); the [agents](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent) and the [clusters](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCluster)
- administrative tools: [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDatalogger) and [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDaemon)

Devices, being the objects delivering or receiving energy, are the key elements of the description of the system: to each device is affected an agent (its owner) and different natures of energy linked to relevant clusters.