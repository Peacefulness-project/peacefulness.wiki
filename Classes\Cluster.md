# Cluster

## Presentation
**Cluster** are objects representing a group of [devices](https://github.com/GAP4HS3/code-one/wiki/Device) using **the same energy**. Devices using multiple energies need multiple clusters. The objective of cluster is to **favour self or local consumption**: during the supervision, a local resolution is performed in every cluster and only the difference between production and consumption is exchanged with outsiders. Note that if the device knows its clusters, the cluster doesn't know the devices it contains.

## Attributes
* `_name` is the name used as a root in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Catalog) entries.
* `_nature` is an object nature which defines nature of the cluster.
* `_is_grid` is a boolean indicating if the cluster is a grid (like the general electric grid). If this is the case, it means that this cluster has access to an infinite quantity of energy (compared to the needs of the modeled problem).
* `_catalog` is the reference to the catalog.

## Catalog entries

* `name.energy_flux` is the quantity of energy exchanged by the cluster with its environment. It corresponds to the current time step

* `name.money_flux` is the quantity of money exchanged by the cluster with its environment. It corresponds to the current time step

## Methods
* `_register` attaches a catalog to the cluster.