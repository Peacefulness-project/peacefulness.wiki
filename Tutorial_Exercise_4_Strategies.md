# Fourth exercise: strategies
### cases/Tutorial/BasicTutorial/exercises/Tutorial_4_Strategies.py

### explanation
The fourth step is to create [strategies](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy). Strategies define the rules applied by the [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator) when they manage energy. Just like [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes_Daemon), each specific strategy corresponds to a subclass. 
Therefore, creating a strategy is like this `subclasses_dictionary["Strategy"]["NameOfTheStrategySubclass"]()`. Subclasses are available [there](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Subclasses).

### task
This exercise requires you to write 3 lines:
* create a strategy "Grid".

* create a strategy "AlwaysSatisfied".

* create a strategy "LightAutarkyFullButFew" with the get_emergency priority.


### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_3_Daemons)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_5_Agents)


