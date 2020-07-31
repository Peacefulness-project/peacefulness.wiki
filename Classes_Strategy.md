# Strategy
## Presentation
**Strategy** is an object with two roles: taking the decision to exchange or not with outside and distribute energy. All aggregators need to be attached to a strategy, but a strategy can be used by several aggregators.


## Programming perspective

### Creation
Creating a strategy requires the following information:
* `name`, which corresponds to the `_name` attribute.
* `description`, which corresponds to the `_name` attribute.

### Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog) entries. It is also added to the `_list`.

* `_catalog` is the reference to the catalog.

* `description` is a description of this strategy.

### Methods
* `reinitialize` resets the keys related to balances.

* `ascendant_phase` makes the balance of needs and formulates the potential call to the superior.

* `distribute_remote_energy` distributes the energy.


