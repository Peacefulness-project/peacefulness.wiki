# Case Creation: a detailed example

This page details the construction of a case by deconstructing a functional main. The example taken is the one described [on the main page](https://github.com/GAP4HS3/code-one/wiki#example-of-study-realized-with-peacefulness).

## imports
toto

    from datetime import datetime
    from time import process_time
    from tools.Utilities import adapt_path
    from common.Core import World
    from common.Supervisor import Supervisor
    from common.Nature import Nature
    from common.Agent import Agent
    from common.Cluster import Cluster
    from common.Datalogger import Datalogger
    import usr.UserDefinedClasses as User

tutu

## time

`pathExport = "published_cases/SFT2020/Results/ControlSimulation"`
`world.set_directory(pathExport)  # registration`


## random seed

