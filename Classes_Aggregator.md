# Aggregator

## Presentation
**Aggregator** are objects representing a gathering of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device) using **the same [nature](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature) of energy**. Devices using multiple energies are attached to multiple aggregators. Supervision choices are performed at the scale of a aggregator. Thus, all aggregators need a [strategy](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy).

Some **aggregators**, called superiors, **can manage other aggregators**, called subaggregators, the same cay they manage devices: subaggregators create couples associating a quantity of energy (to be bought or to be sold) with a price. Then, their superior chooses to serve them or not.


## Creation
Creating an aggregator requires the following information:
* `name`, which corresponds to the `_name` attribute.
* `nature`, the unique nature managed by this aggregator.
* `strategy`, the strategy applied during the supervision.
* `agent`, which corresponds to the `_agent` attribute.
* `superior`, the optional superior aggregator. The default value is `None`, which means that this aggregator has no strategies.
* `efficiency`, the ratio between the quantity of energy received by the aggregator and the quantity of energy given by the superior. The higher, the better. The default value is 1, which means that the quantity received = quantity given.
* `capacity`, the maximum quantity of energy that can be exchanged with the superior.The default value is `inf`, which means that there is no limit.


## Attributes
* `_name` is the root used for the name of the keys in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog).
* `_nature` is an object nature defining the nature of the aggregator.
* `_agent` represents the owner of the aggregator.
* `_catalog` is the reference to the catalog.
* `_devices` is the list of devices managed by this aggregator.
* `_subaggregators` is the list of aggregators managed by this aggregator.
* `superior` is the name of the optional superior.
* `quantities` is a dictionary containing the demands sent to this aggregator by devices and subaggregators.
* `efficiency`is the value of the efficiency between this aggregator and its superior.
* `capacity` is the value of the capacity between this aggregator and its superior.


## Catalog entries
* `quantities_asked` is a dictionary containing the couples quantity/price asked by this aggregator to its superior during the current round.
* `quantities_given` is a dictionary containing the couples quantity/price given to this aggregator by its superior during the current round.
* `energy_bought` is the quantity of energy bought by the aggregator during the round. It is a dictionary separating energy coming from `inside` and `outside`.
* `energy_sold` is the quantity of energy sold by the aggregator during the round. It is a dictionary separating energy coming from `inside` and `outside`.
* `money_earned` is the quantity of money earned by the aggregator during the round. It is a dictionary separating energy coming from `inside` and `outside`.
* `money_spent` is the quantity of money spent by the aggregator during the round. It is a dictionary separating energy coming from `inside` and `outside`.


## Methods
* `ask` is a recursive function. The aggregator calls the method `ask` for all its subaggregators. Then, the aggregator makes local energy balances and then formulate the couple quantity/price to its superior, according to its strategy. This chain is initiated by [world](https://github.com/GAP4HS3/code-one/wiki/Classes_World), who calls this method for all the aggregators without superiors.
* `distribute` is a recursive function. The aggregator distributes the energy available among all its devices and subaggregators. Then it calls the method `distribute` for all its subaggregators. This chain is initiated by world, who calls this method for all the aggregators without superiors.
* `add_device` is a method used by devices to register themselves in the dedicated dictionary of their aggregator.
* `add_subaggregator` is a method used by aggregators to register themselves in the dedicated dictionary of their aggregator.



