# seventh exercise: aggregators
### cases/Tutorial/BasicTutorial/exercises/Tutorial_7_Aggregators.py

### explanation
The seventh step is to create [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator). Aggregators can be in charge of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device) and other aggregators, applying to them its [strategy](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy). An aggregator needs at least a name, a [nature](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature), a strategy and an [agent](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent). Is the aggregator has a superior aggregator, it needs 4 additional information: the superior aggregator, the contract, the efficiency and the maximum capacity (in kW). By default, efficiency is equal to 1 and capacity is infinite.\
Therefore, creating an aggregator is done like this `Aggregator("name", nature, strategy, agent)` or like this `Aggregator("name", nature, strategy, agent, superior_aggregator, contract, efficiency, capacity)`.

### task
This exercise requires you to write 3 lines:
* create a general electrical aggregator called "grid". It is associated with the low voltage electricity nature, applies the "Grid" strategy and is owned by the agent "aggregators_owner".

* create an aggregator called "aggregator_elec". It is associated with the low voltage electricity nature, applies the strategy "AlwaysSatisfied" and owned by the agent "aggregators_owner". Its superior is the aggregator "grid" and its contract is business as usual.

* create an aggregator called "aggregator_heat". It is associated with the low temperature nature, applies the strategy "LightAutarkyFullButFew" and owned by the agent "aggregators_owner". Its superior with the general electrical aggregator, its contract is business as usual "EgoistContract", its efficiency is 3.5. The maximum power is 1 MW from electricity to heat and 0 from heat to electricity.


### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_6_Contracts)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_8_Devices)


