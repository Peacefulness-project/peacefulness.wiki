# Save-Load system --> Outdated

## introduction
`Save` and `load` are methods of world. They allow to re-use easily models used before.

## Save
`Save` gathers all data needed to reconstruct a world in several json files. The choice of JSON comes from 2 main points:
- contrary to the XML, it allows to store tables;
- the syntax is very similar to the one used in python (it is transparent for lists and dictionaries).

These json files are written in the same order that things are declared in the `main`.

Once written, the json files are put into an archive named "save.tar" and deleted. The archive is in `Case_DATE/inputs` or `Case_DATE\inputs`.

## Load
`Load` unpack the archive, and then, file by file, reconstruct the model following the same steps as a traditional main.

## Example of use
### Creation of the world

`name_world = "Disc World"`

`world = World(name_world)  # creation`

### Creation of a catalog

`data = Catalog()  # creation`

`world.set_catalog(data)  # registration`

### Definition of the results directory

`pathExport = "./Results"`

`world.set_directory(pathExport)  # registration`

### definition of a supervisor
Pour le moment, le superviseur etant en stand-by, il est redefini a la main.

### Loading

`world.load("svg.tar")`

### Beginning of the simulation

`world.start()`