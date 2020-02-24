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
* `_parameters`

## Catalog keys
* `name.money_earned`
* `name.money_spent`
* `name.energy_bought`
* `name.energy_sold`
* `name.nature.buying_price`
* `name.nature.selling_price`


## Methods
* `_register`
* `_user_register`
* `reinitialize`
* `_billing`
* `_billing_buying`
* `_billing_selling`
* `_user_billing`
* `effort_modification`
* `quantity_modification`
