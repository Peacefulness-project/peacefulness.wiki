# ninth exercise: automated generation
### cases/Tutorial/BasicTutorial/exercises/Tutorial_9_Automated_generation.py

### explanation
It is also possible to create an important amount of [agents](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent) fastly using the [automated generation of agents](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Automated_generation_of_agents). The idea is to replicate n times a template. This template is the description of an agent in terms of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device) and [contract](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract) types. Predefined templates of agents (like the one used in the exercise) are available in the directory lib/AgentTemplates. The generator also need an unique aggregator for each [nature](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature) and an unique price manager for every nature present in the template. It also needs a name serving as a root name for all the agents, devices and contracts generated.\
Therefore, generating agents using two natures is done like this :
`world.agent_generation("root_name", quantity, "path/to/the/template.json", [aggregator_of_nature_1, aggregator_of_nature_2], {"nature_name_1": price_manager_daemon_1, "nature_name_2": price_manager_daemon_2}, {"daemon_class_1": "daemon_name_1", "daemon_class_2": "daemon_name_2"})`.


### task
This exercise requires you to write 1 line:
* create automatically a group of 50 agents using the template "DummyAgent.json" and under the name "little_district". They are supervised by the aggregators "aggregators_elec" and "aggregators_heat". The management of prices is done by the daemon "price_manager_TOU_elec" for the low voltage electricity, and by the daemon "price_manager_heat" for the low temperature heat.



### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_8_Devices)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_10_Dataloggers)

