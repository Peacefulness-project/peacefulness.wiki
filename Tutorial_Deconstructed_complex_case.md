# Case Creation: a detailed example

This page details the construction of a case by deconstructing a functional main. The example taken is the one described [on the main page](https://github.com/GAP4HS3/code-one/wiki#example-of-study-realized-with-peacefulness).
This script must be place at the root of the project.

## Settings

### imports
The libraries datetime (to manage dates) and os (to indicate the path to the code) are the only external library needed in a main. 

    from datetime import datetime
    from os import chdir


Then come the different objects of the software.

    from src.common.World import World
    from src.common.Nature import Nature

The following import is the pre-defined natures of the software. These natures are those used in the default consumption profiles of the devices and agent profiles.
    
    from lib.DefaultNatures.DefaultNatures import *
    
    from src.common.Agent import Agent
    from src.common.Aggregator import Aggregator
    from src.common.Datalogger import Datalogger

The last import concerns subclasses. The function get_subclasses is a dictionary importing automatically all the subclasses defined. It avoids to import them manually one y one.

    # all the subclasses are imported in the following dictionary
    from src.tools.SubclassesDictionary import get_subclasses

### Setting of the working repertory and creation of the dictionary containing all subclasses

Then, the working repertory is moved to the root of the project (to make all imports work). It is the only line you may change in this part

    chdir("../../../")

Then, the function get_subclasses() is called and the dictionary is put into a dictionary called here "subclasses_dictionary".

    subclasses_dictionary = get_subclasses()


### creation of the [world](https://github.com/GAP4HS3/code-one/wiki/Classes:World)
Creation of a world, to which all the other objects are attached.

    name_world = "disc_world"
    world = World(name_world)  # creation

### Settings
Here, we have to choose a directory where results will be written.

    pathExport = "cases/Tutorial/DeconstructedExample/Results"
    world.set_directory(pathExport)  # registration

Here, we choose the [random seed](https://en.wikipedia.org/wiki/Random_seed) used when generating random numbers is needed. The random seed can be a number or a string. It allows to be sure that 2 identical runs give the same results.

    world.set_random_seed("sunflower")

Last but not least, we have to set a temporal environment: the length of a time step (in hours), the start date and the number of time step simulated. In the following example, we simulate the 14th of May in 2019 with a time step of 0.25 hour (15 minutes). The start date has to be given in the datetime format, available in the [datetime library](https://docs.python.org/3.5/library/datetime.html).

    start_date = datetime(year=2019, month=1, day=1, hour=0, minute=0, second=0, microsecond=0)  # a start date in the datetime format
    world.set_time(start_date,  # time management: start date
                   0.25,  # value of a time step (in hours)
                   24*4)  # number of time steps simulated

## Model
Here begins the real case construction. Objects are defined classes by classes in the following order: natures, daemons, strategies, agents, contracts, aggregators, devices, automated generations of dwellings and dataloggers.
![](https://user-images.githubusercontent.com/45936732/144044611-19937803-c0f1-4a1b-89ef-1e195d8523ca.png)

**Note** that when you create strategies, contracts, devices, daemons (and sometimes dataloggers), you are in fact creating subclasses of them. The following way is used to instantiate classes:
`subclasses["name_of_the_principal_class"]["name_of_the_subclass"](arguments)`

**Note** that, as the software wants to study massive amount of devices, a method to generate them massively is proposed. Meanwhile, it is possible to create them manually, as detailed below. Generally, we generate consumers (thousands dwellings) automatically and producers (wind turbines or PV fields) manually.

### Creation of [natures](https://github.com/GAP4HS3/code-one/wiki/Classes:Nature)
Here, we instantiate three natures of energy.
The following are pre-defined natures. No argument is needed, as they have been already defined elsewhere.

    # low voltage electricity
    LVE = load_low_voltage_electricity()

    # low temperature heat
    LTH = load_low_temperature_heat()
    
The third one is a new nature. It needs a name and a description.
It is created just to illustrate and will not be used later.
    
    # user-made nature
    name = "orgone"
    description = "The mysterious energy of life, according to the pseudo-scientific theory of Wilhelm Reich."
    orgone = Nature(name, description)

### Creation of [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes:Daemon)
As daemons assume diverse functions, their creation heavily depends on which subclass is considered.

Meanwhile, we can divide the following daemons in two blocks. The first manages the prices and need at least two prices: one for buying energy and one for selling energy. Those in relation with contracts need also the identifier that contracts have chosen above.

    # Price Managers
    # this daemons fix a price for a given nature of energy
    price_manager_elec_flat = subclasses_dictionary["Daemon"]["PriceManagerDaemon"]("flat_prices_elec", {"nature": LVE.name, "buying_price": 0.15, "selling_price": 0.11})  # sets prices for TOU rate
    price_manager_elec_TOU = subclasses_dictionary["Daemon"]["PriceManagerTOUDaemon"]("TOU_prices_elec", {"nature": LVE.name, "buying_price": [0.17, 0.12], "selling_price": [0.11, 0.11], "hours": [[6, 12], [14, 23]]})  # sets prices for TOU rate
    flat_prices_manager_heat = price_manager_heat = subclasses_dictionary["Daemon"]["PriceManagerDaemon"]("flat_prices_heat", {"nature": LTH.name, "buying_price": 0.1, "selling_price": 0.08})  # sets prices for flat rate
    
    price_manager_grid = subclasses_dictionary["Daemon"]["PriceManagerDaemon"]("grid_prices", {"nature": LVE.name, "buying_price": 0.2, "selling_price": 0.05})  # sets prices for TOU rate
    
    # limit prices
    # the following daemons fix the maximum and minimum price at which energy can be exchanged
    limit_prices_elec_grid = subclasses_dictionary["Daemon"]["LimitPricesDaemon"]({"nature": LVE.name, "limit_buying_price": 0.2, "limit_selling_price": 0.05})  # sets limit price accepted
    limit_prices_heat_grid = subclasses_dictionary["Daemon"]["LimitPricesDaemon"]({"nature": LTH.name, "limit_buying_price": 0.10, "limit_selling_price": 0.08})  # sets limit prices accepted
    
The second block simulates meteorology. Most of these daemons need a location. The location is the place the meteorological values represent and must have been defined before the case redaction. They can be found in the same directory as the subclass itself (lib/Subclasses/Daemon/NameOfTheSubclass).
    
    # Indoor temperature
    # this daemon is responsible for the value of indoor temperatures in the catalog
    indoor_temperature_daemon = subclasses_dictionary["Daemon"]["IndoorTemperatureDaemon"]()
    
    # Outdoor temperature
    # this daemon is responsible for the value of outside temperature in the catalog
    outdoor_temperature_daemon = subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"]({"location": "Pau"})
    
    # Water temperature
    # this daemon is responsible for the value of the water temperature in the catalog
    water_temperature_daemon = subclasses_dictionary["Daemon"]["ColdWaterDaemon"]({"location": "France"})
    
    # Irradiation
    # this daemon is responsible for updating the value of raw solar irradiation
    irradiation_daemon = subclasses_dictionary["Daemon"]["IrradiationDaemon"]({"location": "Pau"})
    
    # Wind
    # this daemon is responsible for updating the value of raw solar Wind
    wind_daemon = subclasses_dictionary["Daemon"]["WindDaemon"]({"location": "Pau"})

### Creation of [strategies](https://github.com/GAP4HS3/code-one/wiki/Classes:Strategy)
First, we create the strategies. In our case, we manage 2 aggregators: a district heating and a local electrical grid. Here, they are using a different strategy, but an unique strategy can be used for several aggregators.

    # the BAU strategy
    strategy_elec = subclasses_dictionary["Strategy"]["AlwaysSatisfied"]()
    
    # the heat strategy
    strategy_heat = subclasses_dictionary["Strategy"]["SubaggregatorHeatEmergency"]()

Moreover, as the local electrical grid is connected to the national electrical grid, we need to create a strategy representing this national electrical grid.
    
    # the strategy grid, which always proposes an infinite quantity to sell and to buy
    grid_strategy = subclasses_dictionary["Strategy"]["Grid"]()

### Manual creation of [agents](https://github.com/GAP4HS3/code-one/wiki/Classes:Agent)
An agent only needs a name to be created.

    # the first block corresponds to the producers
    PV_producer = Agent("PV_producer")  # creation of an agent
    
    WT_producer = Agent("WT_producer")  # creation of an agent
    
    DHN_producer = Agent("DHN_producer")  # creation of an agent
    
    # the second block corresponds to the grid managers (i.e the owners of the aggregators)
    grid_manager = Agent("grid_manager")  # creation of an agent
    
    local_electrical_grid = Agent("local_electrical_grid")  # creation of an agent
    
    DHN_manager = Agent("DHN_manager")  # creation of an agent

### Manual creation of [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes:Contract)
Contracts need a name, a nature and an identifier. The identifier is used by the contract to get the relevant tariffs: for each identifier, a daemon must be created. This daemon will manage the prices for buying/selling energy. As an example, it is a daemon who is in charge of shifting from on-peak prices to off-peak ones.

    BAU_elec = subclasses_dictionary["Contract"]["EgoistContract"]("BAU_elec", LVE, price_manager_elec_TOU)
    
    cooperative_contract_elec = subclasses_dictionary["Contract"]["CooperativeContract"]("cooperative_contract_elec", LVE, price_manager_elec_flat)  # a contract
    
    cooperative_contract_heat = subclasses_dictionary["Contract"]["CooperativeContract"]("cooperative_contract_heat", LTH, price_manager_heat)
    
    contract_grid = subclasses_dictionary["Contract"]["EgoistContract"]("grid_prices_manager", LVE, price_manager_grid)  # this contract is the one between the local electrical grid and the national one

### Creation of [aggregators](https://github.com/GAP4HS3/code-one/wiki/Classes:Cluster)
Just like for the strategies, where a false strategy was needed to represent the national electric grid, we need to create a aggregator representing it. Consequently, we have to create 3 different aggregators.


**Note** that the order of definition is important: a aggregator must choose its superior aggregator (if it wants one) during its definition. Therefore, the superior has to be created before. Here, the order is the following:
* the national electrical grid
* the local electrical grid, managed by the national electrical grid
* the district heating network, managed by the local electrical grid (via the heatpump)


The national electrical grid aggregator has no superior.
    
    # we create a first aggregator who represents the national electrical grid
    aggregator_name = "Enedis"
    aggregator_grid = Aggregator(aggregator_name, LVE, grid_strategy, grid_manager)

The local electrical grid aggregator has a strategy, who is the national electrical grid. Meanwhile, it doesn't indicate nor the efficiency with which it exchanges with it nor the maximal power of the connection between them. By default, the value of efficiency is 1 (no loss or gain) and the maximal power is the infinite (we can exchange as much energy as we want).

    # here we create a second one put under the orders of the first
    aggregator_name = "general_aggregator"
    aggregator_elec = Aggregator(aggregator_name, LVE, strategy_elec, local_electrical_grid, aggregator_grid, contract_grid)  # creation of a aggregator

The district heating network  has a strategy, who is the local electrical grid. There, as the connection is made with a heatpump, we need a value for the efficiency ( 1 kWh elec = 3.6 kWh heat) and a maximum power (2 MW). Note that in this case, the selling energy value being equal to 0, it is not possible to transform heart into electricity.

    # here we create another aggregator dedicated to heat, under the order of the local electrical grid
    aggregator_name = "Local_DHN"
    aggregator_heat = Aggregator(aggregator_name, LTH, strategy_heat, DHN_manager, aggregator_elec, cooperative_contract_elec, 3.6, {"buying": 2000, "selling": 0})  # creation of a aggregator

### Manual creation of [devices](https://github.com/GAP4HS3/code-one/wiki/Classes:Device)
Devices are quite complex to instantiate. First, they need a name, a contract and an aggregator.
Then, it needs two different profiles, specific to the device subclass: a user profile, modelling the habits of the owner of the device, and a technical profile, modelling the characteristics of the device itself. These profiles can be found in the same directory as the subclass itself (lib/Subclasses/Device/NameOfTheSubclass).
Lastly, some subclasses require parameters. As an example, a surface is needed to create PV panels. All these parameters, ofr each subclass, are presented [here](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Subclasses).
**Note** that if your device is related to several energies, it needs one aggregator and one contract per energy.

    PV_field = subclasses_dictionary["Device"]["PV"]("PV_field", BAU_elec, PV_producer, aggregator_elec, "ECOS", "ECOS_field", {"surface": 2500, "location": "Pau"})  # creation of a photovoltaic panel field
    
    wind_turbine = subclasses_dictionary["Device"]["WindTurbine"]("wind_turbine", cooperative_contract_elec, WT_producer, aggregator_elec, "ECOS", "ECOS", {"location": "Pau"})  # creation of a wind turbine
    
    heat_production = subclasses_dictionary["Device"]["DummyProducer"]("heat_production", cooperative_contract_heat, DHN_producer, aggregator_heat, {"device": "heat"}, {"max_power": 1000})  # creation of a heat production unit


### [Automated creation of agents](https://github.com/GAP4HS3/code-one/wiki/Agent-Generation), with their own contracts and devices
In order to create easily several thousands of dwellings, we created "agent templates". In these templates is specified the devices owned by the agent and the contracts attached to them.
First, you need to give a name to the series of agent, to specify the number of agents and the path to the template you have chosen (some are proposed in lib/AgentTemplates). Then, you need to specify the aggregators to which each device is linked: exactly one aggregator is needed per nature. Last, you have to specify to which range of price the contract is attached.

In the following example, 9 different agent templates are used. Each block corresponds to a different kind of contract.
In each block, three different agents are considered: a people living alone in a flat, 2 people living together in a flat and 5 people living in a house.

    # BAU contracts
    world.agent_generation("A1BAU", 165, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_1_BAU.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    world.agent_generation("A2BAU", 330, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_2_BAU.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    world.agent_generation("M5BAU", 165, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_5_BAU.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    
    # DLC contracts
    world.agent_generation("A1Coop", 200, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_1_DLC.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    world.agent_generation("A2Coop", 400, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_2_DLC.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    world.agent_generation("M5Coop", 200, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_5_DLC.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    
    # Curtailment contracts
    world.agent_generation("A1Curt", 135, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_1_curtailment.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    world.agent_generation("A2Curt", 270, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_2_curtailment.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})
    world.agent_generation("M5Curt", 135, "cases/Tutorial/DeconstructedExample/agent_templates/AgentGitHub_5_curtailment.json", [aggregator_elec, aggregator_heat], {"LVE": price_manager_elec_TOU, "LTH": price_manager_heat}, {"outdoor_temperature_daemon": outdoor_temperature_daemon, "cold_water_temperature_daemon": water_temperature_daemon})


### Creation of [dataloggers](https://github.com/GAP4HS3/code-one/wiki/Classes:Datalogger)
Dataloggers are the objects in charge of exporting the results into files. For basic dataloggers, we create them first and then we add manually the keys we are interested in. Dataloggers need two additional information:
* the name of the file where data will be exported
* the period at which data will be exported. This period must be given in time steps.

The following datalogger exports data related to the producers.

    # datalogger used to get back producer outputs
    producer_datalogger = Datalogger("producer_datalogger", "ProducerBalances.txt")
    
    producer_datalogger.add(f"{PV_producer.name}.LVE.energy_erased")
    producer_datalogger.add(f"{DHN_producer.name}.LTH.energy_erased")
    producer_datalogger.add(f"{WT_producer.name}.LVE.energy_erased")
    producer_datalogger.add(f"{PV_producer.name}.LVE.energy_sold")
    producer_datalogger.add(f"{DHN_producer.name}.LTH.energy_sold")
    producer_datalogger.add(f"{WT_producer.name}.LVE.energy_sold")

Then, there are also specialized dataloggers. The following export automatically balances related to aggregators and natures. Such dataloggers correspond to subclasses defined manually.

    # datalogger for balances
    # these dataloggers record the balances for each agent, contract, nature and  cluster
    nature_balances = subclasses_dictionary["Datalogger"]["NatureBalancesDatalogger"]()
    aggregator_balances = subclasses_dictionary["Datalogger"]["AggregatorBalancesDatalogger"]()

### Optional step: save the case
If you want, you can save the world you've created using the [save command](https://github.com/GAP4HS3/code-one/wiki/Save-Load-system). It is not functional yet.

    world.save()  # saving the world

### Starting the simulation
Starting a simulation consists only in calling a method of world.

    world.start()
