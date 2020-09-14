# Daemon
## Presentation
**Daemon** is an object in charge of modifying values such as meteorological data and tariffs of energy. Each daemon accomplishing a specific task corresponds to a [subclass](/home/tim/PycharmProjects/code-one.wiki/Basic_information_Subclasses). Daemons are activated after the supervision phase, at a frequency defined by the user or imposed by the subclass. Most of these subclasses become mandatory as soon as other elements of the code are created:
* nature "X" => a daemon defining limit prices for the nature "X" 
* [contracts]() of [nature]() "X" => at least one daemon managing price for nature "X"
* HVAC [devices]()=> indoor temperature daemon, outdoor temperature daemon
* PV panels => irradiation daemon and outdoor temperature daemon
* solar thermal collectors or CSP plants => sun position daemon, irradiation daemon and outdoor temperature daemon
* wind turbines => wind daemon
* hot water tank in location "X" => cold water temperature daemon
* electric dams => water flow daemon

## Creation
Information needed to create a daemon vary greatly from one subclass to another. Thus, it is advised to report to each specific subclass. Nonetheless, a very generic example is given below.

Example:

    subclasses_dictionary["Daemon"]["NameOfTheDaemonSubclass"](arguments)

## Programming perspective
### Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog) entries.

* `_period` is number of simulation turns between two activations of the daemon. As an example, a period of 10 means that the daemon will be activated only at turns 0, 10, 20, 30, etc..

* `_next_time` indicates the next turn during which the daemon will be activated.

* `_catalog` is the reference to the catalog.

* `_parameters` is a list containing all the parameters the user can need for his own subclasses. The only purpose of this attribute is to allow user-defined subclasses of daemons to be exported easily for the [save/load](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Save_load_system.md) system.

### Methods
* `_launch` checks if the daemon has to be activated. It it is the case, it calls `_process`.

* `_process` is the core method of daemon. It is there that the user has to program the operations she wants the daemon to do.

* `final_process` is another core method of the daemon.

