# Tutorial: creating a series of cases
Here, we propose a method to create easily a series of cases. Of course, it is possible to do otherwise.

## Principle
The idea is to reduce the creation of a single case to a few parameters and functions. It allows both to accelerate the creation of cases and to reduce the risk of errors.

- identification of the elements of the model varying from one case to another. These elements are our parameters.
- redaction of a script serving as a specific library of functions dedicated to this series of cases. We chose to write one function per element: one function for strategies, one for devices, one for daemons, etc. Use the parameters to adapt the functions when needed.
- redaction of one script per case using the functions. The only thing that has to change from one script to another are the parameters. Such cases are 50 lines long instead of 200-300 and it is easy to check if all is defined correctly.


## Concrete example
### Presentation of the case
The following example is available in the code.
Here, we want to compare the efficiency of two strategies in presence of different levels of renewable penetration.

name of the case | strategy | installed capacity of renewable
----|------|----
Case 1 | strategy 1 | little
Case 2 | strategy 2 | little
Case 3 | strategy 1 | a lot
Case 4 | strategy 2 | a lot



### workspace organization
We create a directory corresponding to our case. Let's call it "DummySeriesOfCases". In this directory, we create two sub-directories, one called "cases_to_run" and another called "buffer".

Then, we create two scripts. The first is our dedicated library, let's call it "CaseBuildingBlocks".
The second is called "Main_Name_of_the_case". The job of this script is to execute all the script found in the "cases_to_run" directory. By putting some cases in "buffer" and some others in "cases_to_run", you select easily the cases you want to run.

Thus, your directory looks like this:

    /DummySeriesOfCases
        /buffer/
        /cases_to_be_run/
        /CaseBuildingBlocks.py
        /MainDummySeriesOfCases.py

### Inclusion of specific data
If your case needs specific data, you can add directories locally. Here, we are using one specific agent_template

### Redaction of the main (_i.e_ the unique file needed to be run manually)
The MainDummySeriesOfCases:

    # execute all files in the sub-directory "cases_to_be_run"
    from os import listdir, chdir
    

The "chdir" function modifies the working directory. As indicated, we put it at the root of the software directory. Not doing that creates problems when writing CaseBuildingBlocks.
**Note** that this paths are correct only when working on an UNIX-based OS.

    chdir("../../")  # the local environment is set at the root of the project
    # it allows to import easily the different modules
    
Then, we indicate the path to "cases_to_be_run".

    path_to_cases = "cases/DummySeriesOfCases/cases_to_be_run/"  # the directories where cases can be found seen from the root of the project
    
The last lines stay untouched.
   
    simulation_mains = listdir(path_to_cases)  # the scripts corresponding to the cases we want to run
    
    for file_path in simulation_mains:
        exec(open(path_to_cases + file_path).read(), globals())  # to execute the different simulations

### Redaction of CasesBuildingBlocks
We have two parameters, the chosen strategy and the renewable proportion.
Two strings are accepted for the chosen strategy: `"strategy_1"` and `"strategy_2"` 
Two strings are accepted for the renewable proportion: `"little"` and `"a_lot"` 

    from datetime import datetime
    
    from src.common.World import World
    from lib.DefaultNatures.DefaultNatures import *
    from src.common.Aggregator import Aggregator
    from src.common.Agent import Agent
    from src.common.Datalogger import Datalogger
    
    from src.tools.SubclassesDictionary import get_subclasses
    subclasses_dictionary = get_subclasses()
    
They are both needed in the first function, in order to give a name to our world.
    
    def create_world_with_set_parameters(chosen_strategy, renewable_capacity):
    
        # ##############################################################################################
        # Creation of the world
        # a world <=> a case, it contains all the model
        # a world needs just a name
        name_world = chosen_strategy + "_" + renewable_capacity + "_renewable"
        world = World(name_world)  # creation
    
        # ##############################################################################################
        # Definition of the path to the files
        pathExport = "cases/Edwin_profiles/Results/" + chosen_strategy + "_" + renewable_capacity + "_renewable"  # directory where results are written
        world.set_directory(pathExport)  # registration
    
        # ##############################################################################################
        # Definition of the random seed to be used
        # The default seed is the current time (the value returned by datetime.now())
        world.set_random_seed("tournesol")
    
        # ##############################################################################################
        # Time Manager
        # it needs a start date, the value of an iteration in hours and the total number of iterations
        start_date = datetime.now()  # a start date in the datetime format
        start_date = start_date.replace(year=2019, month=1, day=1, hour=0, minute=0, second=0, microsecond=0)
        world.set_time(start_date,  # time management: start date
                       1,  # value of a time step (in hours)
                       24 * 365)  # number of time steps simulated
    
        return world

Of course, we need to know which strategy is chosen when creating the strategies for our case. Then, we make a test and instantiate the strategy accordingly.
    
    def create_strategies(chosen_strategy):
        if chosen_strategy == "strategy_1":
            supervisor = subclasses_dictionary["Strategy"]["AlwaysSatisfied"]()
        elif chosen_strategy == "strategy_2":
            supervisor = subclasses_dictionary["Strategy"][f"LightAutarkyEmergency"]()
    
        # the DHN strategy
        supervisor_heat = subclasses_dictionary["Strategy"][f"SubaggregatorHeatEmergency"]()
    
        # the supervisor grid, which always proposes an infinite quantity to sell and to buy
        grid_supervisor = subclasses_dictionary["Strategy"]["Grid"]()
    
        return {"BAU": supervisor, "grid": grid_supervisor, "heat": supervisor_heat}
    
    
    def create_natures():
        # low voltage electricity
        LVE = load_low_voltage_electricity()
    
        # low temperature heat
        LTH = load_low_temperature_heat()
    
        return {"elec": LVE, "heat": LTH}
    
    
    def create_aggregators(natures, strategies):
        # and then we create a third who represents the grid
        aggregator_name = "Enedis"
        aggregator_grid = Aggregator(aggregator_name, natures["elec"], strategies["grid"])
    
        # here we create a second one put under the orders of the first
        aggregator_name = "general_aggregator"
        aggregator_elec = Aggregator(aggregator_name,  natures["elec"], strategies["BAU"], aggregator_grid)  # creation of a aggregator
    
        # here we create another aggregator dedicated to heat
        aggregator_name = "Local_DHN"
        aggregator_heat = Aggregator(aggregator_name,  natures["heat"], strategies["heat"], aggregator_elec, 3.6, 2000)  # creation of a aggregator
    
        return {"grid": aggregator_grid, "elec": aggregator_elec, "heat": aggregator_heat}
    
    
    def create_contracts(natures):
        flat_prices_elec = "flat_prices_elec"
        contratc_elec = subclasses_dictionary["Contract"]["FlatEgoistContract"]("BAU_elec", natures["elec"], flat_prices_elec)
    
        flat_prices_heat = "flat_prices_heat"
        contract_heat = subclasses_dictionary["Contract"]["FlatEgoistContract"]("BAU_heat", natures["heat"], flat_prices_heat)
    
        return [{"elec": contratc_elec, "heat": contract_heat}, {"elec": flat_prices_elec, "heat": flat_prices_heat}]
    
    
    def create_agents():
        PV_producer = Agent("PV_producer")  # the owner of the PV panels
    
        DHN_producer = Agent("DHN_producer")  # the owner of the
    
        return {"PV": PV_producer, "DHN": DHN_producer}
    
We need to know the chosen proportion of renewable to instantiate. We proceed the same way as above, with a test.
    
    def create_devices(world, aggregators, contracts, agents, price_IDs, renewable_capacity):
        if renewable_capacity == "little":
            subclasses_dictionary["Device"]["PV"]("PV_field", contracts['elec'], agents['PV'], aggregators['elec'], "ECOS", "ECOS_field", {"surface": 1000})  # creation of a photovoltaic panel field
        elif renewable_capacity == "a_lot":
            subclasses_dictionary["Device"]["PV"]("PV_field", contracts['elec'], agents['PV'], aggregators['elec'], "ECOS", "ECOS_field", {"surface": 3000})  # creation of a photovoltaic panel field
    
        subclasses_dictionary["Device"]["GenericProducer"]("heat_production", contracts['heat'], agents['DHN'], aggregators['heat'], "ECOS", "ECOS")  # creation of a heat production unit
    
        # DLC contracts
        world.agent_generation(1000, "cases/DummySeriesOfCases/AgentTemplates/dummy_agent_template.json", [aggregators["elec"], aggregators["heat"]], {"LVE": price_IDs["elec"], "LTH": price_IDs["heat"]})
    
    
    def create_daemons(natures, price_IDs):
        # Price Managers
        # these daemons fix a price for a given nature of energy
        subclasses_dictionary["Daemon"]["PriceManagerTOUDaemon"](1, {"nature": natures["elec"].name, "buying_price": [0.12, 0.17], "selling_price": [0.11, 0.11], "hours": [[6, 12], [14, 23]], "identifier": price_IDs["elec"]})  # sets prices for TOU rate
        subclasses_dictionary["Daemon"]["PriceManagerDaemon"](1, {"nature": natures["heat"].name, "buying_price": 0.1, "selling_price": 0.08, "identifier": price_IDs["heat"]})  # sets prices for the system operator
    
        subclasses_dictionary["Daemon"]["GridPricesDaemon"](1, {"nature": natures["elec"].name, "grid_buying_price": 0.18, "grid_selling_price": 0.05})  # sets prices for the system operator
        subclasses_dictionary["Daemon"]["GridPricesDaemon"](1, {"nature": natures["heat"].name, "grid_buying_price": 0.10, "grid_selling_price": 0.08})  # sets prices for the system operator
    
        # Outdoor temperature
        # this daemon is responsible for the value of outdoor temperature in the catalog
        subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"]({"location": "Pau"})
    
        # Indoor temperature
        # this daemon is responsible for the value of indoor temperatures in the catalog
        subclasses_dictionary["Daemon"]["IndoorTemperatureDaemon"]()
    
        # Water temperature
        # this daemon is responsible for the value of the water temperature in the catalog
        subclasses_dictionary["Daemon"]["ColdWaterDaemon"]({"location": "Pau"})
    
        # Irradiation
        # this daemon is responsible for updating the value of raw solar irradiation
        subclasses_dictionary["Daemon"]["IrradiationDaemon"]({"location": "Pau"})
    
    
    def create_dataloggers():
        # datalogger for balances
        # these dataloggers record the balances for each agent, contract, nature and  cluster
        subclasses_dictionary["Datalogger"]["ContractBalanceDatalogger"]()
        subclasses_dictionary["Datalogger"]["AggregatorBalanceDatalogger"]()
        subclasses_dictionary["Datalogger"]["NatureBalanceDatalogger"]()
    
        subclasses_dictionary["Datalogger"]["ECOSAggregatorDatalogger"]()
        subclasses_dictionary["Datalogger"]["GlobalValuesDatalogger"]()
    
        # datalogger used to get back producer outputs
        producer_datalogger = Datalogger("producer_datalogger", "ProducerBalances.txt")
    
        producer_datalogger.add(f"PV_producer.LVE.energy_erased")
        producer_datalogger.add(f"DHN_producer.LTH.energy_erased")
        producer_datalogger.add(f"PV_producer.LVE.energy_sold")
        producer_datalogger.add(f"DHN_producer.LTH.energy_sold")


### Redaction of the different cases
The following example is for case 1, _i.e_ the case with strategy 1 and little renewable.

Almost all the script is identical from one case to another. The parameters are the only things that have to change. 

    
    # ##############################################################################################
    # Initialization
    # ##############################################################################################
    # Importation
    from cases.DummySeriesOfCases.CaseBuildingBlocks import *
   
       
    # parameters
    chosen_strategy = "strategy_1"
    renewable_capacity = "little"
    
    
    # Importation of subclasses
    subclasses_dictionary = get_subclasses()
    
    # world and parameters
    world = create_world_with_set_parameters(chosen_strategy, renewable_capacity)
    
    
    # ##############################################################################################
    # Model creation
    # ##############################################################################################
    
    # Strategies
    strategies = create_strategies(chosen_strategy)
    
    # Natures
    natures = create_natures()
    
    # Contracts
    [contracts, price_IDs] = create_contracts(natures)
    
    # Aggregators
    aggregators = create_aggregators(natures, strategies)
    
    # Agents
    agents = create_agents()
    
    # Devices
    create_devices(world, aggregators, contracts, agents, price_IDs, renewable_capacity)
    
    # Daemons
    create_daemons(natures, price_IDs)
    
    # Dataloggers
    create_dataloggers()
    
    # ##############################################################################################
    # Simulation
    # ##############################################################################################
    world.start()




