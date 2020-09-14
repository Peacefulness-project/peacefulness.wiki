# Sixth exercise: contracts
### cases/Tutorial/BasicTutorial/exercises/Tutorial_6_Contracts.py

### explanation
The sixth step is to create [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract). Contracts define the rules between [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device), [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator) and their aggregator, especially the pricing. Creating a contract requires a name, the [nature](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature) managed by this contract and a [price_manager_daemon](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Subclasses).\
Like [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes_Daemon), each specific contract corresponds to a subclass. Therefore, creating a contract is done like this `subclasses_dictionary["Contract"]["NameOfTheContractSubclass"]("name", nature, price_manager_daemon, {"parameter": value_of_the_prameter})`, parameters being additional information some contract subclasses need.

### task
This exercise requires you to write 3 lines:
* create a contract of 'EgoistContract' type, called "elec_contract_egoist". It is associated with the low voltage electricity nature and with the price manager daemon managing the TOU tariff of the low voltage electricity nature.

* create a contract of 'CurtailmentContract' type, called "elec_contract_curtailment". It is associated with the low voltage electricity nature and with the price manager daemon managing the TOU tariff of the low voltage electricity nature.

* create a contract of 'CooperativeContract' type, called "heat_contract_cooperative". It is associated with the low temperature heat nature and with the price manager daemon managing the flat tariff of the low temperature heat nature.


### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_5_Agents)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_7_Aggregators)


