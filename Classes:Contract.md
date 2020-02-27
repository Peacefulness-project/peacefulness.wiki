# Contract

## Presentation


**Note that, as contracts are generally subclasses, the type signature and the attributes can vary.**


## Creation
Creating a contract requires the following information:
* `name`, which corresponds to the `_name` attribute
* `nature`
* `parameters`


## Attributes
* `_name` is the root used for the name of the keys in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCatalog).
* `_catalog` is the reference to the catalog.
* `_nature`
* `description` is a short description of what the contract does.
* `_parameters` are complementary information needed by subclasses. In the case of contracts, it can be prices.

## Catalog keys
* `name.money_earned` is the quantity of money earned by all the devices having this contract during the current round
* `name.money_spent` is the quantity of money spent by all the devices having  this contract during the current round 
* `name.energy_bought` is the quantity of energy bought by all the devices having  this contract during the current round
* `name.energy_sold` is the quantity of energy sold by all the devices having  this contract during the current round
* `name.nature.buying_price`
* `name.nature.selling_price`


## Methods
* `_register` attaches a catalog to the agent and creates the adequate keys in the catalog.
* `_user_register` performs tasks which are specific to the need of each subclass of contract.
* `reinitialize` resets the keys related to balances.
* `_billing`
* `_billing_buying`
* `_billing_selling`
* `_user_billing`
* `effort_modification`
* `quantity_modification`

## subclasses

There are two main categories 

### existing subclasses
* 