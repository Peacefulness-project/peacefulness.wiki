# Daemon
## Presentation
**Daemon** is an object in charge of specific **tasks which can not be given to another objects**. Specifically, daemons can modify entries in the catalog or even modify "private" attributes of some objects (like changing a contract for an agent). Daemons are activated after the supervision, at a **frequency defined by the user**. Daemon, like [Device](https://github.com/GAP4HS3/code-one/wiki/Classes_Device), act as a **super-class**: **users** are expected to **create** their specific **daemon classes** and **define** the methods **`_user_register` and `process`** by themselves.

## Programming perspective

### Creation
Creating a daemon requires the following information:
* `name`, which corresponds to the `_name` attribute
* `_period` is number of simulation turns between two activations of the daemon. As an example, a period of 10 means that the daemon will be activated only for turns 0, 10, 20, 30, etc.
* `parameters` are optional attribute under the form of a dictionary.


### Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog) entries.

* `_period` is number of simulation turns between two activations of the daemon. As an example, a period of 10 means that the daemon will be activated only for turns 0, 10, 20, 30, etc..

* `_next_time` indicates the next turn during which the daemon will be activated.

* `_catalog` is the reference to the catalog.

* `_parameters` is a list containing all the parameters the user can need for his own subclasses. The only purpose of this attribute is to allow user-defined subclasses of daemons to be exported easily for the [save/load](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld%5CSave-Load-system-%28work-in-progress%29/_edit) system.

### Methods
* `_launch` checks if the daemon has to be activated. It it is the case, it calls `_process`.

* `_process` is the core method of daemon. It is there that the user has to program the operations she wants the daemon to do.



