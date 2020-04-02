# Case Creation: a detailed example

This page details the construction of a case by deconstructing a functional main. The example taken is the one described [on the main page](https://github.com/GAP4HS3/code-one/wiki#example-of-study-realized-with-peacefulness).
This script must be place at the root of the project.
![Global view of construction of a case](https://user-images.githubusercontent.com/45936732/75158549-a2c5f200-5716-11ea-84e8-937f35566d46.png)



### imports

    from datetime import datetime
    from common.Core import World
    from common.Supervisor import Supervisor
    from common.Nature import Nature
    from common.Agent import Agent
    from common.Cluster import Cluster
    from common.Datalogger import Datalogger
    import usr.UserDefinedClasses as User

### creation of the [world](https://github.com/GAP4HS3/code-one/wiki/Classes:World)
Creation of a world, to which all the other objects are attached.

    name_world = "disc_world"
    world = World(name_world)  # creation

### Parameters
Here, we have to choose a directory where results will be written.

    pathExport = "Results/disc_world"
    world.set_directory(pathExport)  # registration

Here, we choose the [random seed](https://en.wikipedia.org/wiki/Random_seed) used when generating random numbers is needed. The random seed can be a number or a string.

    world.set_random_seed("tournesol")

Last but not least, we have to set a temporal environment: the length of a time step (in hours), the start date and the number of time step simulated. In the following example, we simulate the whole 2019 year with a time step of 1 hour. The start date has to be given in the datetime format, available in the [datetime library](https://docs.python.org/3.5/library/datetime.html).

    start_date = start_date.replace(year=2019, month=1, day=1, hour=0, minute=0, second=0, microsecond=0)
    world.set_time(start_date,  # time management: start date
                   1,  # value of a time step (in hours)
                   24*365)  # number of time steps simulated

### Creation of [supervisor](https://github.com/GAP4HS3/code-one/wiki/Classes:Supervisor)
Here begins the real case construction. Basically, objects are first created then registered into world. All objects need an unique name (two objects of different classes can't have the same).
**Note** that when you create supervisors, contracts, devices, daemons (and sometimes dataloggers), you are in fact creating subclasses of them. This means that you have to instantiate directly an object of this subclass. Subclasses can be found in the `usr/` directory.

First, we create the supervisors. In our case, we manage 2 energy grids: a district heating and a local electrical grid. Each of theses grids need a supervisor.

    # the electrical supervisor
    description = "Calls the grid only if can't balance the grid alone"
    name_supervisor = "elec_supervisor"
    supervisor_elec = User.Supervisors.LightAutarkyEmergency.LightAutarkyEmergency(name_supervisor, description)
    world.register_supervisor(supervisor_elec)

    # the heat supervisor
    description = "Always ask to buy energy when it needs something but can't sell."
    name_supervisor = "heat_supervisor"
    supervisor_heat = User.Supervisors.SubaggregatorHeatEmergency.SubaggregatorHeatEmergency(name_supervisor, description)
    world.register_supervisor(supervisor_heat)

Moreover, as the local electrical grid is connected to the national electrical grid, we need to create a supervisor representing this national electrical grid.

    # the supervisor of the national electrical grid, which always proposes an infinite quantity to sell and to buy
    description = "this supervisor represents the national electrical grid behavior. Here, we consider that it has an infinite capacity to give or to accept energy"
    name_supervisor = "benevolent_operator"
    grid_supervisor = User.Supervisors.Grid.Grid(name_supervisor, description)
    world.register_supervisor(grid_supervisor)

### Creation of [natures](https://github.com/GAP4HS3/code-one/wiki/Classes:Nature)
Here, two natures of energy are instantiated: one for energy and another one for heat.

    nature_name = "LVE"
    nature_description = "Low Voltage Electricity"
    elec = Nature(nature_name, nature_description)  # creation of a nature
    world.register_nature(elec)  # registration

    nature_name = "Heat"
    nature_description = "Energy transported by a district heating network"
    heat = Nature(nature_name, nature_description)  # creation of a nature
    world.register_nature(heat)  # registration

### Creation of [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes:Cluster)
Just like for the supervisors, where a false supervisor was needed to represent the national electric grid, we need to create a aggregator representing it. Consequently, we have to create 3 different aggregators.


**Note** that the order of definition is important: a aggregator must choose its superior aggregator (if it wants one) during its definition. Therefore, the superior has to be created before. Here, the order is the following:
* the national electrical grid
* the local electrical grid, managed by the national electrical grid
* the district heating network, managed by the local electrical grid (via the heatpump)


The national electrical grid aggregator has no superior.

    # we create a first aggregator who represents the national electrical grid
    aggregator_name = "Enedis"
    aggregator_grid = Cluster(aggregator_name, elec, grid_supervisor)
    world.register_aggregator(aggregator_grid)  # registration

The local electrical grid aggregator has a supervisor, who is the national electrical grid. Meanwhile, it doesn't indicate nor the efficiency with which it exchanges with it nor the maximal power of the connection between them. By default, the value of efficiency is 1 (no loss or gain) and the maximal power is the infinite (we can exchange as much energy as we want).

    # here we create a second one put under the orders of the first
    aggregator_name = "general_aggregator"
    aggregator_elec = Cluster(aggregator_name, elec, supervisor_elec, aggregator_grid)  # creation of a aggregator
    world.register_aggregator(aggregator_elec)  # registration

The district heating network  has a supervisor, who is the local electrical grid. There, as the connection is made with a heatpump, we need a value for the efficiency ( 1 kWh elec = 3.6 kWh heat) and a maximum power (2 MW).

    # here we create another aggregator dedicated to heat, under the order of the local electrical grid
    aggregator_name = "Local_DHN"
    aggregator_heat = Cluster(aggregator_name, heat, supervisor_heat, aggregator_elec, 3.6, 2000)  # creation of a aggregator
    world.register_aggregator(aggregator_heat)  # registration

### Manual creation of [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes:Contract)

    BAU_elec = User.Contracts.TOUEgoistContract.TOUEgoistContract("BAU_elec", elec, {"selling_price": 0.1, "buying_price": 0.11})
    world.register_contract(BAU_elec)
    
    cooperative_contract_elec = User.Contracts.FlatCooperativeContract.FlatCooperativeContract("cooperative_contract_elec", elec, {"selling_price": 0.1, "buying_price": 0.12})
    world.register_contract(cooperative_contract_elec)
    
    cooperative_contract_heat = User.Contracts.FlatCooperativeContract.FlatCooperativeContract("cooperative_contract_heat", heat, {"selling_price": 0.08, "buying_price": 0.1})
    world.register_contract(cooperative_contract_heat)

### Manual creation of [agents](https://github.com/GAP4HS3/code-one/wiki/Classes:Agent)

    PV_producer = Agent("PV_producer")  # creation of an agent
    world.register_agent(PV_producer)  # registration
    PV_producer.set_contract(elec, BAU_elec)
    
    WT_producer = Agent("WT_producer")  # creation of an agent
    world.register_agent(WT_producer)  # registration
    WT_producer.set_contract(elec, cooperative_contract_elec)
    
    DHN_producer = Agent("DHN_producer")  # creation of an agent
    world.register_agent(DHN_producer)  # registration
    DHN_producer.set_contract(heat, cooperative_contract_heat)


### Manual creation of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes:Device)

    PV_field = User.Devices.NonControllableDevice.PV.PV("PV_field", BAU_elec, PV_producer, aggregator_elec, "ECOS", "ECOS_field", {"surface": 2500})  # creation of a photovoltaic panel field
    world.register_device(PV_field)  # registration of a production device
    
    wind_turbine = User.Devices.NonControllableDevice.WindTurbine.WindTurbine("wind_turbine", cooperative_contract_elec, WT_producer, aggregator_elec, "ECOS", "ECOS")  # creation of a wind turbine
    world.register_device(wind_turbine)  # registration of a production device
    
    heat_production = User.Devices.NonControllableDevice.GenericProducer.GenericProducer("heat_production", cooperative_contract_heat, DHN_producer, aggregator_heat, "ECOS", "ECOS")  # creation of a heat production unit
    world.register_device(heat_production)  # registration of a production device

### [Automated creation of agents](https://github.com/GAP4HS3/code-one/wiki/Agent-Generation), with their own contracts and devices

    # BAU contracts
    world.agent_generation(165, "usr/AgentTemplates/GitHubExample/AgentGitHub_1_BAU.json", [aggregator_elec, aggregator_heat])
    world.agent_generation(330, "usr/AgentTemplates/GitHubExample/AgentGitHub_2_BAU.json", [aggregator_elec, aggregator_heat])
    world.agent_generation(165, "usr/AgentTemplates/GitHubExample/AgentGitHub_5_BAU.json", [aggregator_elec, aggregator_heat])

    # DLC contracts
    world.agent_generation(200, "usr/AgentTemplates/GitHubExample/AgentGitHub_1_DLC.json", [aggregator_elec, aggregator_heat])
    world.agent_generation(400, "usr/AgentTemplates/GitHubExample/AgentGitHub_2_DLC.json", [aggregator_elec, aggregator_heat])
    world.agent_generation(200, "usr/AgentTemplates/GitHubExample/AgentGitHub_5_DLC.json", [aggregator_elec, aggregator_heat])

    # Curtailment contracts
    world.agent_generation(135, "usr/AgentTemplates/GitHubExample/AgentGitHub_1_curtailment.json", [aggregator_elec, aggregator_heat])
    world.agent_generation(270, "usr/AgentTemplates/GitHubExample/AgentGitHub_2_curtailment.json", [aggregator_elec, aggregator_heat])
    world.agent_generation(135, "usr/AgentTemplates/GitHubExample/AgentGitHub_5_curtailment.json", [aggregator_elec, aggregator_heat])


### Creation of [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes:Daemon)

    # Price Managers
    # this daemons fix a price for a given nature of energy
    price_manager_elec = User.Daemons.PriceManagerDaemonTOU.PriceManagerDaemonTOU("Picsou", 1, {"nature": elec.name, "buying_prices": [0.12, 0.17], "selling_prices": [0.11, 0.11], "hours": [[6, 12], [14, 23]]})  # sets prices for flat rate
    price_elec_grid = User.Daemons.GridPricesDaemon.GridPricesDaemon("LVE_tariffs", 1, {"nature": elec.name, "grid_buying_price": 0.2, "grid_selling_price": 0.05})  # sets prices for the system operator
    price_heat_grid = User.Daemons.GridPricesDaemon.GridPricesDaemon("Heat_tariffs", 1, {"nature": heat.name, "grid_buying_price": 0.10, "grid_selling_price": 0.08})  # sets prices for the system operator
    world.register_daemon(price_manager_elec)  # registration
    world.register_daemon(price_elec_grid)  # registration
    world.register_daemon(price_heat_grid)  # registration
    
    # Indoor temperature
    # this daemon is responsible for the value of indoor temperatures in the catalog
    indoor_temperature_daemon = User.Daemons.IndoorTemperatureDaemon.IndoorTemperatureDaemon("Asie", 1)
    world.register_daemon(indoor_temperature_daemon)  # registration
    
    # Outdoor temperature
    # this daemon is responsible for the value of outside temperature in the catalog
    temperature_daemon = User.Daemons.OutdoorTemperatureDaemon.OutdoorTemperatureDaemon("Azzie", 1, {"file": "usr/MeteorologicalData/TemperaturesProfiles/PauTemperatures.json"})
    world.register_daemon(temperature_daemon)  # registration
    
    # Water temperature
    # this daemon is responsible for the value of the water temperature in the catalog
    water_temperature_daemon = User.Daemons.ColdWaterDaemon.ColdWaterDaemon("Mephisto", 1)
    world.register_daemon(water_temperature_daemon)  # registration
    
    # Irradiation
    # this daemon is responsible for updating the value of raw solar irradiation
    irradiation_daemon = User.Daemons.IrradiationDaemon.IrradiationDaemon("Pau")
    world.register_daemon(irradiation_daemon)  # registration
    
    # Wind
    # this daemon is responsible for updating the value of raw solar Wind
    wind_daemon = User.Daemons.WindDaemon.WindDaemon("Pau")
    world.register_daemon(wind_daemon)  # registration

### Creation of [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes:Datalogger)
Dataloggers are the objects in charge of exporting the results into files. For basic dataloggers, we create them first and then we add manually the keys we are interested in. Dataloggers need two additional information:
* the name of the file where data will be exported
* the period at which data will be exported. This period must be given in time steps.

The following datalogger exports data related to the producers.

    # datalogger used to get back producer outputs
    producer_datalogger = Datalogger("producer_datalogger", "ProducerBalances.txt", 1)
    world.register_datalogger(producer_datalogger)  # registration
    
    producer_datalogger.add(f"{PV_producer.name}.LVE.energy_erased")
    producer_datalogger.add(f"{DHN_producer.name}.Heat.energy_erased")
    producer_datalogger.add(f"{WT_producer.name}.LVE.energy_erased")
    producer_datalogger.add(f"{PV_producer.name}.LVE.energy_sold")
    producer_datalogger.add(f"{DHN_producer.name}.Heat.energy_sold")
    producer_datalogger.add(f"{WT_producer.name}.LVE.energy_sold")

Then, there are also specialized dataloggers. The following export automatically balances related to aggregators and natures. Such dataloggers correspond to subclasses defined manually.

    # datalogger for balances
    # these dataloggers record the balances for nature and  aggregator.
    aggregator_balances = User.Dataloggers.Balances.ClusterBalanceDatalogger()
    nature_balances = User.Dataloggers.Balances.NatureBalanceDatalogger()
    world.register_datalogger(aggregator_balances)  # registration
    world.register_datalogger(nature_balances)  # registration

### Optional step: save the case
If you want, you can save the world you've created using the [save command](https://github.com/GAP4HS3/code-one/wiki/Save-Load-system). It is not functional yet.

    world.save()  # saving the world

### Starting the simulation
Starting a simulation consists only in calling a method of world.

    world.start()

What happens during a round is explained [here](https://github.com/GAP4HS3/code-one/wiki/Progress-of-a-round)

