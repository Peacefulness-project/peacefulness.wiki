### Nature

## Presentation
A **nature** is an object which serves to identify and separate the different types of energy present in the simulation. Once they are defined, nature objects are not active during the simulation (they have no methods called during the simulation).


## Attributes

* `_list` is a class attribute containing all the natures defined. It serves to avoid double definition. 

* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Catalog) entries. It is also added to the `_list`.

* `description` is a description of the nature type. As an example, "low voltage electricity" could be a description for a nature whose name is "elec".

* `_grid` indicates if a grid is present or no for this nature.

## Pre-defined natures
Natures are used to define consumption profiles of devices and agent templates. Therefore, the natures used in our default profiles and templates are hard-coded.
