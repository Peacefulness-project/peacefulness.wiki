# ninth exercise: automated generation
### cases/Tutorial/BasicTutorial/exercises/Tutorial_9_Automated_generation.py

### explanation
It is also possible to create an important amount of [agents]() fastly using the [automated generation of agents](). The idea is to replicate n times a template. This template is the description of an agent in terms of [devices]() and [contract]() types. Predefined templates of agents (like the one used in the exercise) are available in the directory lib/AgentTemplates. The generator also need an unique aggregator for each [nature]() ad an unique price manager for every nature present in the template.\
Therefore, generating agents using two natures is done like this `world.agent_generation(quantity, "path/to/the/template.json", [aggregator_nature_1, aggregator_nature_2], {"nature_name_1": price_manager_daemon_1, "nature_name_2": price_manager_daemon_2})`.


### task
This exercise requires you to write 1 line:
* create automatically 50 agents using the template "DummyAgent.json". They are supervised by the aggregators "aggregators_elec" and "aggregators_heat". The management of prices is done by the daemon "price_manager_TOU_elec" for the low voltage electricity, and by the daemon "price_manager_heat" for the low temperature heat.



### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_8_Devices)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_10_Dataloggers)

