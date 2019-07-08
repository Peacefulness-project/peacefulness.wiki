### Save/Load system

## introduction
`Save` and `load` are methods of world. They allow to re-use easily models used before.

## Save
`Save` gathers all data needed to reconstruct a world in several json files. The choice of JSON comes from 2 main points:
- contrary to the XML, it allows to store tables;
- the syntax is very similar to the one used in python (with lists and dictionaries).

These json files are written in the same order that things are declared in the `main`.

Once written, the json files are put into an archive named "svg.tar" and deleted. The archive is in `Case_DATE/inputs` or `Case_DATE\inputs`.

## Load

## Example of use

