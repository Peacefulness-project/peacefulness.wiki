# Agent
## Presentation
An **agent** represents the **owner of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device) and [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator)**, like people, enterprises, institutions, etc. Agents can also "own" other agents: it allows to represent the hierarchical structure of some organisations (like universities "owning" laboratories).
An agent can own devices, aggregators and agents using **different [energy natures](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature)**.\
In the code, they do not have an active role but are useful to get meaningful data like the money spent by a housing or the energy produced by a renewable company owning multiple means of production.

### Creation
Creating an agent requires the following information:
* `name`, a string used to identify the agent. **It must be different from other names given to other objects, whatever their class**.
* `superior`, an object of class agent corresponding to the `_superior` attribute. It is optional.

The following lines are an example of the creation of two agents. agent_1 is not owned by anybody but is the superior of agent_2.

    agent_1 = Agent("someone")
    agent_2 = Agent("another_one", agent_1)

## Programming perspective
### Attributes
* `_name` is a string used in all the keys related to this agent in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog).
* `_contracts` is a dictionary containing the contract chosen for each energy nature. Contract are currently a keyword but it can change.
* `_catalog` is the reference to the catalog.
* `_superior` is the potential owner of this agent.

### Catalog keys
* `name.money_spent` is the dynamic value of money spent by the agent.
* `name.money_earned` is the dynamic value of money earned by the agent.

The following keys exist for each nature present in the agent:
* `name.nature.energy_bought` is the quantity of energy received during the round.
* `name.nature.energy_sold` is the quantity of energy delivered during the round.
* `name.nature.energy_erased` is the quantity of energy  during the round.

If the agent is equipped with a temperature-related device, the following keys are added:
* `name.current_indoor_temperature` is the temperature in the agent building at the current time step
* `name.previous_indoor_temperature` is the temperature in the agent building at the previous time step

### Methods
* `report` reports the different values beared by the agent to its superior if it has one.
* `reinitialize` resets the keys related to balances at the beginning of each turn.



