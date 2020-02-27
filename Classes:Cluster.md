# Cluster

## Presentation
**Cluster** are objects representing a gathering of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDevice) using **the same [nature](https://github.com/GAP4HS3/code-one/wiki/Classes%5CNature) of energy**. Devices using multiple energies are attached to multiple clusters. Supervision choices are performed at the scale of a cluster. Thus, all clusters need a [supervisor](https://github.com/GAP4HS3/code-one/wiki/Classes%5CSupervisor).

Some **clusters**, called superiors, **can manage other clusters**, called subclusters, the same cay they manage devices: subclusters create couples associating a quantity of energy (to be bought or to be sold) with a price. Then, their superior chooses to serve them or not.


## Creation
Creating a cluster requires the following information:
* `name`, which corresponds to the `_name` attribute.
* `nature`, the unique nature managed by this cluster.
* `supervisor`, the strategy applied during the supervision.
* `superior`, the optional superior cluster. The default value is `None`, which means that this cluster has no supervisors.
* `efficiency`, the ratio between the quantity of energy received by the cluster and the quantity of energy given by the superior. The higher, the better. The default value is 1, which means that the quantity received = quantity given.
* `capacity`, the maximum quantity of energy that can be exchanged with the superior.The default value is `inf`, which means that there is no limit.


## Attributes
* `_name` is the root used for the name of the keys in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCatalog).
* `_nature` is an object nature defining the nature of the cluster.
* `_catalog` is the reference to the catalog.
* `_devices` is the list of devices managed by this cluster.
* `_subclusters` is the list of clusters managed by this cluster.
* `superior` is the name of the optional superior.
* `quantities` is a dictionary containing the demands sent to this cluster by devices and subclusters.
* `efficiency`is the value of the efficiency between this cluster and its superior.
* `capacity` is the value of the capacity between this cluster and its superior.


## Catalog entries
* `quantities_asked` is a dictionary containing the couples quantity/price asked by this cluster to its superior during the current round.
* `quantities_given` is a dictionary containing the couples quantity/price given to this cluster by its superior during the current round.
* `energy_bought` is the quantity of energy bought by the cluster during the round. It is a dictionary separating energy coming from `inside` and `outside`.
* `energy_sold` is the quantity of energy sold by the cluster during the round. It is a dictionary separating energy coming from `inside` and `outside`.
* `money_earned` is the quantity of money earned by the cluster during the round. It is a dictionary separating energy coming from `inside` and `outside`.
* `money_spent` is the quantity of money spent by the cluster during the round. It is a dictionary separating energy coming from `inside` and `outside`.


## Methods
* `_register` attaches a catalog to the cluster.
* `ask` is a recursive function. The cluster calls the method `ask` for all its subclusters. Then, the cluster makes local energy balances and then formulate the couple quantity/price to its superior, according to its supervisor. This chain is initiated by [world](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld), who calls this method for all the clusters without superiors.
* `distribute` is a recursive function. The cluster distributes the energy available among all its devices and subclusters. Then it calls the method `distribute` for all its subclusters. This chain is initiated by world, who calls this method for all the clusters without superiors.