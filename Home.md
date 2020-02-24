# PEACEFULNESS
## Platform for transverse evaluation of control strategies for multi-energy smart grids

Coordinators: Dr E. Franquet, Dr S. Gibout (erwin.franquet@univ-pau.fr, stephane.gibout@univ-pau.fr)

Contributors (alphabetical order): Dr E. Franquet, Dr S. Gibout, T. Gronier


## Presentation
-->éléments de contexte

PEACEFULNESS is a program designed to perform real-time management of energy grids. Its main principle is its ability to act at the scale of devices, by two means: by delaying the beginning of devices(dishwashers, washing machines,...) or by modulating the power given to them (heating or HVAC). Furthermore, it integrates the notion of contracts: according to the contract they have, consumers and producers are not managed the same way by the supervisor.
It is able to simulate different energies at the same time and to manage interactions between them.


## Main features
PEACEFULNESS is able to simulate **multi-energy grids**, including **several thousands of consumers or producers** each with its **several devices** and its **own contracts**. Moreover, **different strategies of supervision** are available.

![Grid representation](https://user-images.githubusercontent.com/45936732/75159325-38ae4c80-5718-11ea-98f9-b57c86dd9d43.png)

### not added yet
Are scheduled:
* storage: storage devices are a must-have in smart grids, as they are a way to reduce the problem caused by renewable energy plants.
* forecasting: integrating a forecaster in our supervisors would allow them to do far smarter choices.


## Code general philosophy
PEACEFULNESS is written in **Python** and is [object-oriented](https://en.wikipedia.org/wiki/Object-oriented_programming): it means that the main entities in relation (devices, consumers/producers, supervisors, etc) are modeled as separated [classes](https://github.com/GAP4HS3/code-one/wiki/Classes/), each class being defined by its attributes (its characteristics) and its methods (the actions it performs).

That being said, some classes gather elements whose behaviors are very different: devices, supervisors, daemons, contracts and dataloggers. When it is the case, we create sub-classes: while being identical from the outside, their methods can vary greatly from one subclass to another. The advantage of such an organization is to facilitate the addition of new classes.

Let's take the example of a PV field: like all devices, a PV field has to inform the supervisor of the quantity of energy it produces. Meanwhile, the calculation of this quantity is specific to PV panels.

Then, creating a case consists essentially in creating different elements of the different classes in a predefined-order.

Details of what is happening during the resolution can be found [here](https://github.com/GAP4HS3/code-one/wiki/Progress-of-a-round).

## Example of a case
The following drawing illutrates an example of a study realized with PEACEFULNESS. 

![IllustrationCase](https://user-images.githubusercontent.com/45936732/75093918-8c892c00-5586-11ea-91a2-6144704a2305.png)

### physical description
There, we simulated a micro-grid composed of **2000 dwellings** and of **local renewable energy production**: PV panels, a biomass plant and a wind turbine. Each dwelling has its own devices and its own contracts regarding electricity and heat. Moreover, these dwellings have 2 characteristics, its type and the number of occupants. These characteristics [modify the global consumption](https://github.com/GAP4HS3/code-one/wiki/Agent-Generation) of the dwelling.

Here, the PV panels are put apart from the dwellings: they correspond to a PV field. Meanwhile, we could have integrated these PV panels directly in the dwellings: this case, they would have corresponded to PV installed on roofs. It wouldn't have changed the energy involved, but it would have changed the bills of the dwellings.

_TABLEAU DESCRIPTION SANS CONTRATS_

We considered **two grids**. On the one hand, the **district heating network** covers the needs of domestic heating and hot water. On the other hand, there is an **electric local grid**, linked to the national electric grid and to the DHC via a heatpump.

The idea is that if we have an excess or default of electricty in our micro-grid, we still have the possibility access to the national electric grid. If there is a default of heating, the local electric grid can supply the district heating network using the heat pump. (If there is an excess of heating, we consider that it could be always be dissipated.)

### economic description
We considered here that **contracts among our dwellings vary**: they can choose a classical contract, where the supervisor is obliged to serve them; a DLC contract, where the supervisor can report some consumptions; and a curtailment contract, where the supervisor has the possibility to directly prohibits the consumption. The repartition is detailed below:

_TABLEAU CONTRATS_

Concerning the renewable plants, we considered that our PV panels couldn't be curtailed (as it is quite complicated to do that) but that our wind turbine and our biomass plant could be (as it is far easier to curtail them).


### supervision
Here, we need two supervisors: one for the local electric grid and another one for the district heating. A supervisor has two main tasks: defining what quantities he wants to the grid, and at which price; distributing the energy among devices. 

Here, our **electric supervisor** is a "**light autarky**" one: it exchanges with the national electric grid only when it can't balance the grid. Then, it **distributes energy by decreasing [emergency](missing_link)**.

The **supervisor of the district heating** asks the electric grid **as soon as something is missing**, and **distributes by decreasing emergency**.

### results
Our simulation can export a wide range of data. The **global self-consumption rate** of the micro-grid; the average **bill paid by dwellings** for each month or the **quantity of energy produced/consumed** for each energy and for every timestep would be good candidates here.


The **code** used to generate this example is detailed [here](https://github.com/GAP4HS3/code-one/wiki/Tutorial-to-create-a-case).

## publications and proceedings
