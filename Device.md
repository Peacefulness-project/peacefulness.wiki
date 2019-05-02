# Device

## Presentation
The **device** class regroups all the points of **consumption, production, storage or conversion**. The main role of these object is to manage their energy: they ask or propose some energy and then adapt themselves to the decisions of the [supervisor](https://github.com/GAP4HS3/code-one/wiki/Supervisor).

This class serves as a basic class gathering generic methods and attributes for devices. Then, to each specific kind of device (PV panel, dishwasher, heating, battery, etc) corresponds a specific class (which can be user-defined). 
In Device definition, some methods are declared but not defined. It allows to have known methods to call for [world](https://github.com/GAP4HS3/code-one/wiki/World) and the [supervisor](https://github.com/GAP4HS3/code-one/wiki/Supervisor), and at the same time, allows the user to adapt the treatment that has to be done.

Each device must be attached to an [agent](https://github.com/GAP4HS3/code-one/wiki/Agent), who represents its owner and can be attached to a [cluster](https://github.com/GAP4HS3/code-one/wiki/Cluster).
A device instance can represent a lone device or a group of device having the same properties (like a PV plant).

## Attributes

## Methods