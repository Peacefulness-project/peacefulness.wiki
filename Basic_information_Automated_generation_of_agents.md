# Generator of agents
## Presentation
This generator was made in order to give an easy way to simulate thousands of [agents](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent) with coherence: each agent has the same set of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device), with the same [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract), linked to the same [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes_Daemon) and attached to the same [aggregator](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator). The agent composition is described in another file called a [template](https://github.com/GAP4HS3/code-one/wiki/Advanced_utilisation_Agent_templates). 
 

## Utilisation
The generator is a method of [world](https://github.com/GAP4HS3/code-one/wiki/Classes_World). A lot of different parameters are required, as illustrated by the following line:
`world.agent_generation("root_name", quantity, "path/to/the/template.json", [aggregator_of_nature_1, aggregator_of_nature_2], {"nature_name_1": price_manager_daemon_1, "nature_name_2": price_manager_daemon_2}, {"daemon_class_1": "daemon_name_1", "daemon_class_2": "daemon_name_2"})`

* "root_name": this string is used at the beginning of the name of all objects created by the generator. For example, the 5th agent created will have the name "root_name_template_name_5";
* quantity: the number of agents created by the generator;
* "path/to/the/template.json": the relative path to the template (written in the [json](https://www.json.org/json-en.html) format);
* aggregators: one and only one aggregator is needed for each nature;
* price managers daemons: daemons necessary to set price levels for the agents created. Like aggregators, one and only one is needed by nature;
* other daemons: other daemons, especially meteorological daemons. Theoretically, there is no obligation to have one or several of them. In practice, they will almost always be needed (the daemon in charge of the outdoor temperature, for example, becomes necessary as soon as space heating or cooling appears).



