# PEACEFULNESS
## Platform for transverse evaluation of control strategies for multi-energy smart grids

Coordinators: Dr E. Franquet, Dr S. Gibout (erwin.franquet@univ-pau.fr, stephane.gibout@univ-pau.fr)

Contributors (alphabetical order): Dr E. Franquet, Dr S. Gibout, T. Gronier


## Presentation
PEACEFULNESS is a program designed to perform real-time management of energy grids. It is based on a techno-economic approach. Its main principle is its ability to act at the scale of devices, by two means: by delaying the beginning of devices(dishwashers, washing machines,...) or by modulating the power given to them (heating or HVAC). It is able to simulate different energies at the same time and to manage interactions between them. It will take into account the possibility to store energy.

## Main features
PEACEFULNESS is able to simulate **multi-energy grids**, including **several thousands of consumers or producers** each with its **several devices** and its **own contracts**. Moreover, **different strategies of supervision** are available.

## General philosophy
PEACEFULNESS is written in Python and is [object-oriented](https://en.wikipedia.org/wiki/Object-oriented_programming): it means that the main entities in relation (devices, consumers/producers, supervisors, etc) are modeled as separated classes, each class being defined by its attributes (its characteristics) and its methods (the actions it performs).
That being said, some classes gather elements whose behaviors are very different. When it is the case, we create sub-classes: while being the same for the outside, 
Let's take the example of a PV field: like all devices, a PV field has to inform the supervisor of the quantity of energy it produces. Meanwhile, the calculation of this quantity is specific to PV panels.


## Example of study realized with PEACEFULNESS
The following illustration is an example of a study realized with PEACEFULNESS. 

![A simulation including electricity and district heating network](https://user-images.githubusercontent.com/45936732/74726311-879f4200-523f-11ea-8b80-07552b5b9790.png)

There, we considered **two grids**. On the one hand, the **district heating network** covers the needs of domestic heating and hot water and is alimented by thermal solar captors. On the other hand, the **electric local grid** is alimented by PV panels and is linked to the national electric grid and to the DHC via a heatpump.

Theses grids are in charge of 2000 dwellings with the following characteristics:

_TABLEAU_

## publications list ?

### Initialization
In PEACEFULNESS, each case is equivalent to a ["world"](https://github.com/GAP4HS3/code-one/wiki/Classes%5CWorld), which is the object containing all others. During the initialization phase, the user has to add in a predefined order the different elements needed. There are three main kinds of elements:
- the parameters of the case: the chosen time step and start date; the path in which results will be exported and the seed used for random number generation
- the modelling of the system: the [natures](https://github.com/GAP4HS3/code-one/wiki/Classes%5CNature); the [devices](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDevice); the [agents](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent) and the [clusters](https://github.com/GAP4HS3/code-one/wiki/Classes%5CCluster)
- administrative tools: [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDatalogger) and [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDaemon)

Devices, being the objects delivering or receiving energy, are the key elements of the description of the system: to each device is affected an agent (its owner) and different natures of energy linked to relevant clusters.
