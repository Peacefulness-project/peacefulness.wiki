# Contract

## Presentation
**Contract** are objects situated between [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device) and [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator). They complete and modify [messages exchanged](https://github.com/GAP4HS3/code-one/wiki//home/tim/PycharmProjects/code-one.wiki/Advanced_utilisation_Messages_exchanged) between both: they add a price for energy and manage the power the aggregator has on the device. To eachkind of contract is associated a [subclass](/home/tim/PycharmProjects/code-one.wiki/Basic_information_Subclasses).

## Creation
The creation of a contract requires the following information:
* `name`, a string used to identify the contract. **It must be different from other names given to other objects, whatever their class**.
* `nature`, the only nature associated to this contract.
* `price_manager_daemon`, the daemon managing the tariffs applied by this contract.
* `parameters` are additional attributes needed by some subclasses. They take the form of a dictionary.
**Note that, as contracts are subclasses, the attributes vary.**

Example:

    subclasses_dictionary["Contract"]["NameOfTheContractSubclass"]("name", nature, price_manager_daemon, {"parameter": value_of_the_parameter})

## Programming perspective
### Attributes
* `_name` is the root used for the name of the keys in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog).

* `_nature`, the only nature associated to this contract.

* `description` is a short description of what the contract does.

* `_daemon_name` is the name of the daemon managing the prices for this contract.

* `_parameters` is a list containing all the parameters the user can need for his own subclasses. The only purpose of this attribute is to allow user-defined subclasses of daemons to be exported easily for the [save/load](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Save_load_system) system.

* `_catalog` is the reference to the catalog.

### Catalog keys
* `name.money_earned` is the quantity of money earned by all the devices having this contract during the current round
* `name.money_spent` is the quantity of money spent by all the devices having  this contract during the current round 
* `name.energy_bought` is the quantity of energy bought by all the devices having  this contract during the current round
* `name.energy_sold` is the quantity of energy sold by all the devices having  this contract during the current round.


### Methods
* `reinitialize` resets the keys related to balances.
* `contract_modification` adds a price and may modify the message sent by the devices during the ascendant phase.
* `billing` may modify the message sent by the aggregator to the device during the descendant phase.


