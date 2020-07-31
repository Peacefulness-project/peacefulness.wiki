# Catalog

## Presentation
The **catalog** is an object **containing data**. All [classes](https://github.com/GAP4HS3/code-one/wiki/Classes) use keys of the catalog. It is needed for them to **communicate with the rest of the model**. Moreover, only data published in the catalog can be exported and, consequently, **saved in a file**. The idea of such a catalog is to avoid multiple references between objects of the model.

## Programming perspective

### Creation

Catalogs are automatically instantiated by [worlds](https://github.com/GAP4HS3/code-one/wiki/Classes_World) when they are created.

### Attributes
* `_data` is the dictionary containing all the data published by the other objects.

### Methods
* `add` adds an key to the data dictionary. A value can be given, but it's optional. None is the default value.
* `set` changes the value of a pre-existing key. 
* `get` returns the value of the key given in argument.
* `remove` removes the desired key in the catalog.