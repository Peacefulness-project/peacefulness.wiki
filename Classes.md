# Classes

### Initialization
In PEACEFULNESS, each case is equivalent to a ["world"](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld), which is an object containing all others. During the initialization phase, the user has to create the objects in the following order:
* parameters: length of the run, time step, seed used for random generation.
* [supervisors](https://github.com/GAP4HS3/code-one/wiki/Classes\Supervisor): object in charge of maintaining the energy balance of the system
* [natures](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent):
* [clusters](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCluster):
* contracts: 
* agents:
* devices: 
* daemons:
* dataloggers: objects in charge of exporting the results.

An example of how a code is built is available [here](https://github.com/GAP4HS3/code-one/wiki/Tutorial-to-create-a-case).