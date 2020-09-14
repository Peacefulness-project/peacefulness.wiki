# Datalogger

## Presentation
**Datalogger** is an object managing the results dedicated to **export tables of data**: if you want to save **some data** from the simulation, you have to **put them in a datalogger**. Each datalogger creates a file (you choose the name) in which data will be written. This file is put in a "output" directory being in the "path" directory defined in [World](https://github.com/GAP4HS3/code-one/wiki/Classes_World). Dataloggers are also in charge of tracing graphs, using [graph options](https://github.com/GAP4HS3/code-one/wiki/Classes_GraphOptions), and naming the labels. Dataloggers can be created both as "normal" dataloggers" and as [subclasses](/home/tim/PycharmProjects/code-one.wiki/Basic_information_Subclasses).

## Creation
The creation of a datalogger is made in 2 steps. First, the datalogger itself is created, requiring the following information:
* `name`, which corresponds to the `_name` attribute.
* `filename`, which corresponds to the `_filename` attribute.
* `period`, which corresponds to the `_period` attribute. It can be an integer or "global". Default, the datalogger is activated at each turn.
* `graph_options`, define the format of the graph and the graph type. A GraphOption is available by default.
* `graph_labels`, the labels of the axis. Default, the X label is called "X" and the Y label "Y".

Then, the keys you are interested in are added one by one using the method add of the datalogger. It requires the following information:
* key: the name of the key you want to add.
* graph status: if the series has to be drawn as an "X" axis, an "Y" axis or an "Y2" axis.
* graph style: the kind of drawing. It can be "lines" or "points".
* graph legend: the name of the series.


Example of the creation of a "normal" datalogger:

    datalogger = Datalogger("daily_energy_balances", "DailyEnergyBalances", 24, graph_options, graph_labels)
    
    datalogger.add("key_1", "X")    
    datalogger.add("key_2", "Y", graph_style="points", "graph_legend_2")
    datalogger.add("key_3", "Y2", graph_style="lines", "graph_legend_3")

Otherwise, you can create datalogger subclasses. Most of them accept a period and graph_options as optional arguments.

Example of the instantiation of a datalogger subclass:

    subclasses_dictionary["Datalogger"]["NameOfTheDataloggerSubclass"](arguments)
    
## Programming perspective
### Attributes
* `_name` is the name used in the [catalog](https://github.com/GAP4HS3/code-one/wiki/Classes_Catalog) entries.

* `_filename` is the name of the file where the data will be written.

* `_sum` is a Boolean indicating if, in case the period > 1, numerical data between two exports has to be integrated.

* `_list` contains the catalog entries that will be exported. `_list` is filled by the method `add`. Note that simulation time and physical time is always added.

* `_period` is number of simulation turns between two activations of the datalogger. As an example, a period of 10 means that the datalogger will be activated only for turns 0, 10, 20, 30, etc.

* `_global` is a flag indicating if data has to be regularly collected or if only a final view is needed.

* `_buffer` stores the data between two exports if the period > 1. It allows to get the min, the max and the mean between 2 activations.

* `_next_time` indicates the next turn during which the daemon will be activated.

* `_catalog` is the reference to the catalog.

### Methods
* `_add` adds the name of a catalog entry to `_list`.

* `_add_all` adds the name of all entries of the catalog to `_list`. Seeing the size of the catalog, it's recommended to create several dataloggers instead.

* `_data_processing` is a function returning the min, the max and the mean of numeric data if period > 1. It is currently not possible to disable this option.

* `_data_sum` returns, for numeric data, the sum of all the values taken between two activations.

* `_launch` is called by world and checks if the datalogger has to be activated. If it is the case, it calls `save`. If it is the first turn of simulation, it calls `save_header`.

* `_regular_process` exports the data in the file. If period > 1, it calls `data_processing` and writes the min, the max and the mean in the file.

* `_global_process` calculates the min, the max, the mean and the sum of the keys in `_list` all over the simulation. 

* `_save_header` writes the name of the catalog entries being exported in the file. They serve as columns headers.


