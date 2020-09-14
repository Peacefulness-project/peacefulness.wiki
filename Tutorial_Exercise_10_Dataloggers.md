# tenth exercise: dataloggers
### cases/Tutorial/BasicTutorial/exercises/Tutorial_10_Dataloggers.py

### explanation
The penultimate step is to create [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes_Datalogger). Datloggers export data in a ".txt" format and are also in charge of preformating graphs. 

#### Key export
Both the datalogger class and subclasses are used when creating a case. Same as in the previous exercises, dataloggers subclasses can be found [there](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Subclasses) and need different arguments one from another: `subclasses_dictionary["Device"]["NameOfTheDataloggerSubclass"](period, graph_options)`.


A simple datalogger is created in two steps. First, the datalogger itself is created: `datalogger = Datalogger("name", "filename", period, graph_options, graph_labels)`. By default, the period is 1 iteration (the datalogger is activated at each turn) and graph_options and graph_labels are optional.

Then, the keys are added one by one using the method add: `datalogger.add("name", function, graph_status, graph_style, graph_legend)`. The only necessary information is the name of the key.

#### Graphs
Defining the settings of a graph is made in 3 steps. First, you create a [graph options object](https://github.com/GAP4HS3/code-one/wiki/Classes_GraphOptions)

### task
This exercise require you to write 24 lines:
* create a datalogger of the subclass "SelfSufficiencyDatalogger" with a period of 1

* create a datalogger of the subclass "NatureBalancesDatalogger" with a period "global"


* create a graph_option object exporting in "csv" format

* create a datalogger called "consumer_datalogger_1", exporting data to the file "ConsumerData1", with a period of 2 rounds and creating a graph in csv

* add to the datalogger "consumer_datalogger_1" the key "simulation_time" as the "X" axis

* add to the datalogger "consumer_datalogger_1" the key "consumer.LVE.energy_bought" as a "Y" axis


* create a graph_option object exporting in "csv" and in "LaTeX" formats, with a "single_series" graph type

* create a datalogger called "consumer_datalogger_2", exporting data to the file "ConsumerData2", with a period of 2 rounds and creating a graph in csv and in LaTeX

* add to the datalogger "consumer_datalogger_2" the key "simulation_time" as the "X" axis

* add to the datalogger "consumer_datalogger_2" the key "consumer.LVE.energy_bought" as a "Y" series

* add to the datalogger "consumer_datalogger_2" the key "consumer.LTH.energy_bought" as a "Y" series


* create a graph_option object exporting in "csv" and in "LaTeX" formats, with a "multiple_series" graph_type

* create a datalogger called "consumer_datalogger_3", exporting data to the file "ConsumerData3", with a period of 4 rounds and creating a graph in csv and in LaTeX

* add to the datalogger "consumer_datalogger_3" the key "simulation_time" as the "X" axis

* add to the datalogger "consumer_datalogger_3" the key "consumer.LVE.energy_bought" as a "Y" series, with "$\alpha$" as a legend and with a graph style "lines"

* add to the datalogger "consumer_datalogger_3" the key "consumer.LTH.energy_bought" as a "Y" series, with "$\beta$" as a legend and with a graph style "points"


* create a graph_option object exporting in "csv", in "LaTeX" and in "matplotlib" formats, with a "multiple_series" graph_type

* create a datalogger called "consumer_datalogger_4", exporting data to the file "ConsumerData4", with a period of 4 rounds and creating a graph in csv, in LaTeX and in matplotlib, with a "multiple_series" graph type.

* add to the datalogger "consumer_datalogger_4" the key "simulation_time" as the "X" axis

* add to the datalogger "consumer_datalogger_4" the key "consumer.LVE.energy_bought" as a "Y" series and with "$P_1$" as a legend

* add to the datalogger "consumer_datalogger_4" the key "consumer.LTH.energy_bought" as a "Y" series, and with "$P_2$" as a legend

* add to the datalogger "consumer_datalogger_4" the key "consumer.LTH.energy_bought" as a "Y2" series, with "$\mathcal{C}$" as a legend and with a graph style "points"


### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_9_Automated_generation)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_11_Launch_simulations_save_load_case)


