# Device

## Presentation
The **device** class regroups all the points of **consumption, production, storage or conversion**. The main role of these object is to manage their energy: they ask or propose some energy and then adapt themselves to the decisions of the [strategy](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy).

This class serves as a basic class gathering generic methods and attributes for devices. 3 different types of devices have been defined: non-controllable devices (devices for an immediate need with no adaptation possible like TV or lights), shiftable devices (devices for a non immediate need, like washing machines) and adjustable devices (devices whose power can be adapted, like heating).
Then, to each [specific kind of device](https://github.com/GAP4HS3/code-one/wiki/User%5CClasses%5CDevices/_edit) (PV panel, dishwasher, heating, battery, etc) corresponds a specific class (which can be user-defined) which inherits from one the above great types of devices. Thus, it gives to the user the possibility to modify the behavior of the devices. Therefore, the user has to create [profiles](https://github.com/GAP4HS3/code-one/wiki/User%5CData%5CConsumption-profiles) for each device.

In Device definition, some methods are declared but not defined. It allows to have known methods to call for [world](https://github.com/GAP4HS3/code-one/wiki/World) and the [strategy](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy), and at the same time, allows the user to adapt the treatment that has to be done.

Each device must be attached to an [agent](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent), who represents its owner and is attached to a [aggregator](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator).
A device instance can represent a lone device or a group of device having the same properties (like a PV plant).

## Programming perspective

### Creation
Creating a device requires the following information:
* `name`, which corresponds to the `_name` attribute.
* `contracts`, which corresponds to the values in the `_natures` attribute.
* `agent`, which corresponds to the `_agent` attribute.
* `aggregator`, which corresponds to the `_name` attribute.
* `filename`, which corresponds to the `_filename` attribute.
* `user_profile_name`, which corresponds to the `_user_profile` attribute.
* `usage_profile_name`, which corresponds to the `_usage_profile` attribute.
* `parameters` are optional attribute under the form of a dictionary.

### Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog) entries.

* `_filename` is the path to the file containing the data used by the device. It is in this file that the different profiles of devices and users will be found. Consequently, these files are attached to a subclass of device. We recommend that the file and the subclass bear the same name and that the file is defined by default in the `__init__` function.

* `_moment` indicates the number of the iteration in the ongoing period. This number is used to identify if the device wants to start.

* `_period` is an entire that represents the number of iterations corresponding to the duration of the period. It follows that **the period must be a multiple of the time step chosen by the user**. Periods are usually of 24h (a day), 168h (a week) or 86 400h (a year).

* `_offset` represents the potential delay between the period and the beginning of the year (i.e 01/01/xxxx 0AM). It allows e.g, to create device used during midnight (which would be otherwise the end of a daily period) or to implement annual periods that do not start the 01/01/xxxx (e.g, the 21/12 can be more appropriate to create a function giving the sunset hour).

* `_user_profile_name` is the keyword that represents the user profile chosen (when the owner uses it). This keyword must be one of the predefined user profiles in the file linked with `_filename`.

* `_user_profile` is a list indicating always when the device is active and, sometimes, more information about the user needs. Its content depends on the subclass to which the device belongs: for some heating, e.g, the consumption depends  on the temperature wished by the user.

* `_usage_profile_name` is the keyword that represents the usage profile chosen(how much it consumes or how much time it lasts). This keyword must be one of the predefined user profiles in the file linked with `_filename`.

* `_usage_profile`is a list containing data related to the device itself. Its content depends on the subclass to which the device belongs: a computer or a TV will have only its consumption where a heating device will have its max power specified.

* `_natures` is a dictionary. Keys are [natures](https://github.com/GAP4HS3/code-one/wiki/Classes_Nature) objects and values are the [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator) related to them.

* `_agent` is the [agent](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent) which owns the device. Note that the agent doesn't know which devices are in its possession. 

* `_catalog` is the reference to the catalog.

### Catalog entries

* `name.priority` designs the priority of a need. Priority goes from 0 to 1. When priority = 1, it means that the need of the device has to be fulfilled. When a device doesn't need anything, its priority is set to 0. However, a priority of 0 doesn't mean that a device doesn't ask anything (as its the quantity of energy asked or delivered which matters for that).

For each nature in `_natures`, the following entries are created:
* `name.nature.energy_wanted` is the quantity of energy for a specific nature which is asked or proposed by the device at the current iteration.

* `name.name_of_the_energy.energy_accorded` is the quantity of energy for a specific nature which is delivered or accepted by the strategy to the device at the current iteration.

Note that the quantity asked/proposed for energy X can depends on the quantity asked/proposed for energy Y (co-generation, e.g). Later, assigning a "main energy" for multi-energy devices is considered.

### Methods
* `reinitialize` resets the keys related to balances.

* `_update` asks the device for their needs for the current moment of the simulation. It is user-defined, as, depending of the device, this function can differ a lot.

* `_react` updates the device according to the choices made by the supervision. It performs operations common  to all devices (it just updates time now) and calls `_user_react` method which performs specific operations.

* `_user_react` is an user-defined method which updates the device according to the choices made by the supervision (if it has been completely served, partially served, not served at all or served over the nominal).


### Simulation of devices
PEACEFULNESS can simulate energy systems. Consequently, it proposes diverse devices, but need profiles of consumption for each.
The choice we made here was to separate profiles in two parts:
- user profiles, which are related to the habits of the agents (like the hour they come back from work or the size of the household)
- usage profiles, which are related to the device itself (like the nature of energy used by the device or its consumption)
The problem we encountered was that the three different types of devices cannot be handled the same way. Therefore, the content of user and usage profiles vary according to the type of the device.

These profiles are written on the same file (usr/DevicesProfiles/"NameOfTheDevice".json)
Then, during the definition of the device, you have to specify the name of each profile.


