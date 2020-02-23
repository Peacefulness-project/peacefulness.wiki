# Case Creation: a detailed example

This page details the construction of a case by deconstructing a functional main. The example taken is the one described [on the main page](https://github.com/GAP4HS3/code-one/wiki#example-of-study-realized-with-peacefulness).

### imports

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

### creation of the world
Creation of a [world](), to which all the other objects are attached.

    name_world = "disc_world"
    world = World(name_world)  # creation

### Parameters
Here, we have to choose a directory where results will be written.

    pathExport = "results/disc_world"
    world.set_directory(pathExport)  # registration

Here, we choose the [random seed](https://en.wikipedia.org/wiki/Random_seed) used when generating random numbers is needed. The random seed can be a number or a string.

    world.set_random_seed("tournesol")

Last but not least, we have to set a temporal environment: the length of a time step (in hours), the start date and the number of time step simulated. In the following example, we simulate the whole 2019 year with a time step of 1 hour. The start date has to be given in the datetime format, available in the [datetime library](https://docs.python.org/3.5/library/datetime.html).

    start_date = start_date.replace(year=2019, month=1, day=1, hour=0, minute=0, second=0, microsecond=0)
    world.set_time(start_date,  # time management: start date
                   1,  # value of a time step (in hours)
                   24*365)  # number of time steps simulated

### Creation of supervisor
Here, we create the supervisors.

    # the electrical supervisor
    description = "Always serves everybody, whatever it can cost to him."
    name_supervisor = "elec_supervisor"
    supervisor_elec = User.Supervisors.AlwaysSatisfied.AlwaysSatisfied(name_supervisor, description)
    world.register_supervisor(supervisor_elec)

    # the heat supervisor
    description = "Always serves everybody, whatever it can cost to him."
    name_supervisor = "heat_supervisor"
    supervisor_heat = User.Supervisors.SubclusterHeatEmergency.SubclusterHeatEmergency(name_supervisor, description)
    world.register_supervisor(supervisor_heat)

    # the supervisor grid, which always proposes an infinite quantity to sell and to buy
    description = "this supervisor represents the ISO. Here, we consider that it has an infinite capacity to give or to accept energy"
    name_supervisor = "benevolent_operator"
    grid_supervisor = User.Supervisors.Grid.Grid(name_supervisor, description)
    world.register_supervisor(grid_supervisor)

### Creation of natures

    nature_name = "LVE"
    nature_description = "Low Voltage Electricity"
    elec = Nature(nature_name, nature_description)  # creation of a nature
    world.register_nature(elec)  # registration

    nature_name = "Heat"
    nature_description = "Energy transported by a district heating network"
    heat = Nature(nature_name, nature_description)  # creation of a nature
    world.register_nature(heat)  # registration

### Creation of clusters

    # we create a first cluster who represents the national electrical grid
    cluster_name = "Enedis"
    cluster_grid = Cluster(cluster_name, elec, grid_supervisor)
    world.register_cluster(cluster_grid)  # registration

    # here we create a second one put under the orders of the first
    cluster_name = "general_cluster"
    cluster_elec = Cluster(cluster_name, elec, supervisor_elec, cluster_grid, 1, 100000)  # creation of a cluster
    world.register_cluster(cluster_elec)  # registration

    # here we create another cluster dedicated to heat, under the order of the local electrical grid
    cluster_name = "Local_DHN"
    cluster_heat = Cluster(cluster_name, heat, supervisor_heat, cluster_elec, 3.6, 2000)  # creation of a cluster
    world.register_cluster(cluster_heat)  # registration

### Manual creation of contracts

    BAU_elec = User.Contracts.TOUEgoistContract.TOUEgoistContract("BAU_elec", elec, {"selling_price": 0.1, "buying_price": 0.11})
    world.register_contract(BAU_elec)
    
    cooperative_contract_elec = User.Contracts.FlatCooperativeContract.FlatCooperativeContract("cooperative_contract_elec", elec, {"selling_price": 0.1, "buying_price": 0.12})
    world.register_contract(cooperative_contract_elec)
    
    cooperative_contract_heat = User.Contracts.FlatCooperativeContract.FlatCooperativeContract("cooperative_contract_heat", heat, {"selling_price": 0.08, "buying_price": 0.1})
    world.register_contract(cooperative_contract_heat)

### Manual creation of agents

    PV_producer = Agent("PV_producer")  # creation of an agent
    world.register_agent(PV_producer)  # registration
    PV_producer.set_contract(elec, BAU_elec)
    
    WT_producer = Agent("WT_producer")  # creation of an agent
    world.register_agent(WT_producer)  # registration
    WT_producer.set_contract(elec, cooperative_contract_elec)
    
    DHN_producer = Agent("DHN_producer")  # creation of an agent
    world.register_agent(DHN_producer)  # registration
    DHN_producer.set_contract(heat, cooperative_contract_heat)


### Manual creation of devices

    PV_field = User.Devices.NonControllableDevice.PV.PV("PV_field", BAU_elec, PV_producer, cluster_elec, "ECOS", "ECOS_field", {"surface": 2500})  # creation of a photovoltaic panel field
    world.register_device(PV_field)  # registration of a production device
    
    wind_turbine = User.Devices.NonControllableDevice.WindTurbine.WindTurbine("wind_turbine", cooperative_contract_elec, WT_producer, cluster_elec, "ECOS", "ECOS")  # creation of a wind turbine
    world.register_device(wind_turbine)  # registration of a production device
    
    heat_production = User.Devices.NonControllableDevice.GenericProducer.GenericProducer("heat_production", cooperative_contract_heat, DHN_producer, cluster_heat, "ECOS", "ECOS")  # creation of a heat production unit
    world.register_device(heat_production)  # registration of a production device

### Automated creation of agents, with their own contracts and devices

    # BAU contracts
    world.agent_generation(500, "usr/AgentTemplates/SFT2020/AgentSFT_1_BAU.json", [cluster_elec, cluster_heat])
    world.agent_generation(1000, "usr/AgentTemplates/SFT2020/AgentSFT_2_BAU.json", [cluster_elec, cluster_heat])
    world.agent_generation(500, "usr/AgentTemplates/SFT2020/AgentSFT_5_BAU.json", [cluster_elec, cluster_heat])
    
    # DLC contracts
    world.agent_generation(0, "usr/AgentTemplates/SFT2020/AgentSFT_1_DLC.json", [cluster_elec, cluster_heat])
    world.agent_generation(0, "usr/AgentTemplates/SFT2020/AgentSFT_2_DLC.json", [cluster_elec, cluster_heat])
    world.agent_generation(0, "usr/AgentTemplates/SFT2020/AgentSFT_5_DLC.json", [cluster_elec, cluster_heat])
    
    # Curtailment contracts
    world.agent_generation(0, "usr/AgentTemplates/SFT2020/AgentSFT_1_curtailment.json", [cluster_elec, cluster_heat])
    world.agent_generation(0, "usr/AgentTemplates/SFT2020/AgentSFT_2_curtailment.json", [cluster_elec, cluster_heat])
    world.agent_generation(0, "usr/AgentTemplates/SFT2020/AgentSFT_5_curtailment.json", [cluster_elec, cluster_heat])

### Creation of daemons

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

### Creation of dataloggers

    # datalogger used to get back producer outputs
    producer_datalogger = Datalogger("producer_datalogger", "ProducerBalances.txt")
    world.register_datalogger(producer_datalogger)  # registration
    
    producer_datalogger.add(f"{PV_producer.name}.LVE.energy_erased")
    producer_datalogger.add(f"{DHN_producer.name}.Heat.energy_erased")
    producer_datalogger.add(f"{WT_producer.name}.LVE.energy_erased")
    producer_datalogger.add(f"{PV_producer.name}.LVE.energy_sold")
    producer_datalogger.add(f"{DHN_producer.name}.Heat.energy_sold")
    producer_datalogger.add(f"{WT_producer.name}.LVE.energy_sold")

    # datalogger for balances
    # these dataloggers record the balances for each agent, contract, nature and  cluster
    contract_balances = User.Dataloggers.Balances.ContractBalanceDatalogger()
    cluster_balances = User.Dataloggers.Balances.ClusterBalanceDatalogger()
    nature_balances = User.Dataloggers.Balances.NatureBalanceDatalogger()
    world.register_datalogger(contract_balances)  # registration
    world.register_datalogger(cluster_balances)  # registration
    world.register_datalogger(nature_balances)  # registration
    
    ECOS_agent_datalogger = User.Dataloggers.ECOSDatalogger.ECOSAgentDatalogger("month")
    ECOS_cluster_datalogger = User.Dataloggers.ECOSDatalogger.ECOSClusterDatalogger()
    global_values_datalogger = User.Dataloggers.ECOSDatalogger.GlobalValuesDatalogger()
    world.register_datalogger(ECOS_agent_datalogger)  # registration
    world.register_datalogger(ECOS_cluster_datalogger)  # registration
    world.register_datalogger(global_values_datalogger)  # registration

## Notes
* two objects of different classes can't have the same name;