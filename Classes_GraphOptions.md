# GraphOptions
## Presentation
Graph options define the format of the graph and the type of drawing: "single_series" correspond to a graph with a single Y axis and "multiple_series" to a graph with 2 Y axis.
 
 The formats available are "csv", "LaTeX" and "matplotlib". While "csv" returns a csv file, "LaTeX" returns a tex file ready for compilation and "matplotlib" returns a python file ready to be run.
 
## Creation
Creating a GraphOptions requires the following information:
* choose one or several export formats.
* choose a type of drawing between "single_series", "multiple_series", where two Y2 axis are present.

Example:

    graph_options = GraphOptions(["csv", "LaTeX"], "single_series")
    
    Datalogger("toto", "Toto", 1, graph_options)

*TODO: ajouter images en exemple*


## Programming perspective
*later*