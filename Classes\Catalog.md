# Catalog

## Presentation
The **catalog** is an object **containing data**. Most objects contains a reference to the catalog. It is needed for them to **communicate with the rest of the model**. Moreover, only data published in the catalog can be exported and, consequently, **saved in a file**. The idea of such a catalog is to avoid multiple references between objects of the model.
A [world](https://github.com/GAP4HS3/code-one/wiki/World) contains only one catalog. It is advised to re-use the same catalog if you create several worlds (which is quite unusual). 

## Attributes
* `_data` is the dictionary containing all the data published by the other objects.

## Methods
* `add` adds an entry to the data dictionary. A value can be given, but it's optional. None is the default value.
* `set` changes the value of a pre-existing entry. 
* `get` returns the value of the key given in argument.