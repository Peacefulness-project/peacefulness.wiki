# Contract

## Presentation
**Contract** are objects situated between devices and aggregators. They modify messages exchanged between both: they add a price for energy and manage the power the aggregator has on the device. 

**Note that, as contracts are generally subclasses, the type signature and the attributes can vary.**

## Programming perspective

### Creation
Creating a contract requires the following information:
* `name`, which corresponds to the `_name` attribute
* `nature`, which corresponds to the `_nature` attribute.
* `daemon`, which corresponds to the `_daemon_name` attribute.
* `parameters` are optional attribute under the form of a dictionary.


### Attributes
* `_name` is the root used for the name of the keys in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog).

* `_nature`, the unique nature in relation with this contract.

* `description` is a short description of what the contract does.

* `_daemon_name` is the daemon managing the prices for this contract.

* `_parameters` is a list containing all the parameters the user can need for his own subclasses. The only purpose of this attribute is to allow user-defined subclasses of daemons to be exported easily for the [save/load](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld%5CSave-Load-system-%28work-in-progress%29/_edit) system.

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


