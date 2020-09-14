# Strategy
## Presentation
**Strategy** is an object with 2 roles: taking the decision to exchange or not with outside and distribute energy. Several possibilities are available for the 2 roles. All [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator) need to be attached to a strategy, but a strategy can be used by several aggregators. Each strategy corresponds to a [subclass](/home/tim/PycharmProjects/code-one.wiki/Basic_information_Subclasses).

## Creation
Strategy subclasses do not need any argument.

Example:

    subclasses_dictionary["Strategy"]["NameOfTheStrategySubclass"]()

## Programming perspective
### Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog) entries. It is also added to the `_list`.

* `_catalog` is the reference to the catalog.

* `description` is a description of this strategy.

### Methods
* `reinitialize` resets the keys related to balances.

* `ascendant_phase` makes the balance of needs and formulates the potential call to the superior.

* `distribute_remote_energy` distributes the energy.


