### Nature

## Presentation
A **nature** is an object which serves to identify and separate the different types of energy present in the simulation. Once they are defined, natures do not play an active role during the simulation. All the natures used in the different profiles are pre-defined.

## Pre-defined natures
Natures are used to define consumption profiles of devices and agent templates. Therefore, the natures used in our default profiles and templates are hard-coded and can be imported using the following line:
    
    from lib.DefaultNatures.DefaultNatures import *
and can be instantiated with following function:
    
    load_complete_name_of_the_nature()
    
As an example, for low voltage electricity, the function is the following:

    load_low_voltage_electricity()

    
The list of the pre-defined natures is the following:
* LVE: Low Voltage Electricity
* HVE: High Voltage Electricity
* LTH: Low Temperature Heat
* MTH: Medium Temperature Heat
* HTH: High Temperature Heat
* LTC: Low Temperature Coldness
* HTC: High Temperature Coldness
* LPG: Low Pressure Gas
* HPG: High Pressure Gas

## Creation
The creation of a nature requires the following information:
* `name`, which corresponds to the `_name` attribute.
* `description` is a short description of the nature.

## Programming perspective

### Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog) entries. It is also added to the `_list`.

* `_catalog` is the reference to the catalog.

* `description` is a description of the nature type. As an example, "low voltage electricity" could be a description for a nature whose name is "elec".

### Catalog keys
* `name.energy_produced`, total of energy of this nature produced during the round
* `name.energy_consumed`, total of energy of this nature consumed during the round
* `name.money_spent`, energy received by the nature during the current round
* `name.money_earned`, energy delivered by the nature during the current round

### Methods
* `reinitialize` resets the keys related to balances.


