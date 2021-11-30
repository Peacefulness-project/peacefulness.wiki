# Classes

### Initialization
In PEACEFULNESS, each case is equivalent to a ["world"](https://github.com/GAP4HS3/code-one/wiki/Classes_World), which is an object containing all others. In a world, all the data needed to be shared by different objects are put into a [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog). **Strategies, contracts and devices** are the core classes of PEACEFULNESS. When creating a case, the user has to create the objects in the following order:
* parameters: length of the run, time step, seed used for random generation.
* [agents](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent): agent represent the owner of devices and aggregators. They bear useful information (bills, energy curtailed, etc) but do noy play an active role. 
* [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator): aggregators are in charge of applying a strategy to devices ad other aggregators. 
* [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract): contracts are in charge of adding non-physical data (such as price) to information sent to aggregators. They are associated to devices and aggregators.
* [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes_Daemon): daemons are in charge of updating data that can't be updated by other entities. For example, meteorological data is managed by daemons.
* [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes_Datalogger): dataloggers are in charge of exporting the results and creating graphs.
* [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device): devices represent equipment consuming, producing, converting or *later: storing* energy. They are associated to an agent, an aggregator and a contract.
* [natures](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature): each nature corresponds to a kind of energy. Nature do not bear any physical constraints.
* [strategies](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy): strategies are in charge of telling to the aggregators how to exchange with outside and how to distribute energy.

A tutorial is available [here](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_0_Presentation)
A script corresponding to a complete run is decomposed and analysed [here](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Deconstructed_complex_case) with detailed explanation.


