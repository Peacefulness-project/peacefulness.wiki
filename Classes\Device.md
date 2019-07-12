# Device

## Presentation
The **device** class regroups all the points of **consumption, production, storage or conversion**. The main role of these object is to manage their energy: they ask or propose some energy and then adapt themselves to the decisions of the [supervisor](https://github.com/GAP4HS3/code-one/wiki/Supervisor).

This class serves as a basic class gathering generic methods and attributes for devices. Then, to each specific kind of device (PV panel, dishwasher, heating, battery, etc) corresponds a specific class (which can be user-defined). 
In Device definition, some methods are declared but not defined. It allows to have known methods to call for [world](https://github.com/GAP4HS3/code-one/wiki/World) and the [supervisor](https://github.com/GAP4HS3/code-one/wiki/Supervisor), and at the same time, allows the user to adapt the treatment that has to be done.

Each device must be attached to an [agent](https://github.com/GAP4HS3/code-one/wiki/Agent), who represents its owner and can be attached to a [cluster](https://github.com/GAP4HS3/code-one/wiki/Cluster).
A device instance can represent a lone device or a group of device having the same properties (like a PV plant).

## Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Catalog) entries.

* `_natures` is a dictionary. Keys are [natures](https://github.com/GAP4HS3/code-one/wiki/Nature) objects and values are the [clusters](https://github.com/GAP4HS3/code-one/wiki/Cluster) related to them.

* `_inputs` is a dictionary, which, for each nature, gives the quantity of energy needed.

* `_outputs` is a dictionary, which, for each nature of energy, gives the quantity of energy proposed.

* `_agent` is the [agent](https://github.com/GAP4HS3/code-one/wiki/Agent) which owns the device. Note that the agent doesn't know which devices are in its possession. 

* `_catalog` is the reference to the catalog.

## Catalog entries

* `priority` designs the priority of a need. Priority goes from 0 to 1. When priority = 1, it means that the need of the device has to be fulfilled. When a device doesn't need anything, its priority is set to 0. However, a priority of 0 doesn't mean that a device doesn't ask anything (as its the quantity of energy asked or delivered which matters for that).

For each nature in `_natures`, the following entries are created:
* `X.asked_energy` is the quantity of energy of nature X which is asked by the device at the instant t

* `X.proposed_energy` is the quantity of energy of nature X which is proposed by the device at the instant t

Note that the quantity asked/proposed for energy X can depends on the quantity asked/proposed for energy Y (cogeneration, e.g). 

## Methods
* `_register_device` attaches a catalog to the device and create catalog entries relevant to all devices.

* `_register` is the method called by world. It just calls `_register_device` and `_user_register`.

* `_user_register` performs tasks which are specific to the needs of the user when it defines her device.

* `_update` asks the device for their needs for the current moment of the simulation. It is user-defined, as, depending of the device, this function differs a lot. Moreover, it allows to use different methods for modeling 

* `_react` is an user-defined method which updates the device according to the choices made by the supervision (if it has been completely served, partially served, not served at all or served over the nominal).
