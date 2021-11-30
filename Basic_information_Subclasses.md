# Available Subclasses
In this file are detailed all subclasses available in PEACEFULNESS, following the template. Remember that it is possible to create its own subclasses.


### Template
A description of the subclass.

A list of the expected arguments expected to instantiate this subclass.
    
    
    subclasses_dictionary["ClassName"]["SubclassName"](arguments)
    
When arguments are related to some datafiles, a list of the accepted arguments is given.


## Strategy

### AlwaysSatisfied
This strategy always satisfy the needs. It needs to have a superior able to fulfill these needs.

It does not need any argument.


    subclasses_dictionary["Strategy"]["AlwaysSatisfied"]()
    
### AutarkyEmergency
This strategy always refuses to exchange with outside. It distributes energy by decreasing emergency of the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["AutarkyEmergency"]()

### AutarkyPartial
This strategy always refuses to exchange with outside. It distributes energy equally between all the devices.

It does not need any argument.


    subclasses_dictionary["Strategy"]["AutarkyPartial"]()
    
### AutarkyQuantity
This strategy always refuses to exchange with outside. It distributes energy by decreasing quantity of the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["AutarkyQuantity"]()

### AutarkyRevenues
This strategy always refuses to exchange with outside. It distributes energy by decreasing revenues brought by the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["AutarkyRevenues"]()

### Grid
This strategy represents the national grid. It is modeled as a an infinite buyer or seller.

It does not need any argument.


    subclasses_dictionary["Strategy"]["Grid"]()
    
### LightAutarkyEmergency
This strategy exchange with outside only when it is necessary. It distributes energy by decreasing emergency of the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["LightAutarkyEmergency"]()

### LightAutarkyPartial
This strategy exchange with outside only when it is necessary. It distributes energy equally between all the devices.

It does not need any argument.


    subclasses_dictionary["Strategy"]["LightAutarkyPartial"]()

### LightAutarkyPrice
This strategy exchange with outside only when it is necessary. It distributes energy by decreasing price associated with the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["LightAutarkyPrice"]()
    
### LightAutarkyQuantity
This strategy exchange with outside only when it is necessary. It distributes energy by decreasing quantity of the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["LightAutarkyQuantity"]()
    
### SubaggregatorHeatEmergency
This strategy can only buy and not sell to its superior. It distributes energy by decreasing emergency of the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["SubaggregatorHeatEmergency"]()
    
### SubaggregatorHeatPartial
This strategy can only buy and not sell to its superior. It distributes energy equally between all the devices.

It does not need any argument.


    subclasses_dictionary["Strategy"]["SubaggregatorPartial"]()
    
### SubaggregatorHeatRevenues
This strategy can only buy and not sell to its superior. It distributes energy by decreasing revenues brought by the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["SubaggregatorHeatRevenues"]()
    
### WhenProfitableEmergency
This strategy exchange only when it c*makes some benefits. It distributes energy by decreasing emergency of the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["WhenProfitableEmergency"]()
    
### WhenProfitablePartial
This strategy exchange only when it c*makes some benefits. It distributes energy equally between all the devices.

It does not need any argument.


    subclasses_dictionary["Strategy"]["WhenProfitablePartial"]()
    
### WhenProfitableRevenues
This strategy exchange only when it c*makes some benefits. It distributes energy by decreasing revenues brought by the need.

It does not need any argument.


    subclasses_dictionary["Strategy"]["WhenProfitableRevenues"]()
    
    
## Contract

### CooperativeContract
In this contract, it is possible to be shifted or to undergo power adjustment.

Its arguments are the following:
* name: the name of the contract
* nature: the nature of the energy managed by the contract
* identifier: the name of the daemon in charge of managing prices for this contract.


    subclasses_dictionary["Contract"]["EgoistContract"]("name", nature, name_of_the_daemon)
    
### CurtailmentContract
In this contract, it is possible to be curtailed.

Its arguments are the following:
* name: the name of the contract
* nature: the nature of the energy managed by the contract
* identifier: the name of the daemon in charge of managing prices for this contract.


    subclasses_dictionary["Contract"]["CurtailmentContract"]("name", nature, name_of_the_daemon)

### EgoistContract
In this contract, customers always get what they desire.

Its arguments are the following:
* name: the name of the contract
* nature: the nature of the energy managed by the contract
* identifier: the name of the daemon in charge of managing prices for this contract.


    subclasses_dictionary["Contract"]["EgoistContract"]("name", nature, name_of_the_daemon)

### ThresholdPricesContract
In this contract, energy is asked/proposes only when the price is below/above a defined value.

Its arguments are the following:
* name: the name of the contract
* nature: the nature of the energy managed by the contract
* identifier: the name of the daemon in charge of managing prices for this contract.
* buying_threshold: the price below which energy is bought
* selling_threshold: the price above which energy is sold


    subclasses_dictionary["Contract"]["ThresholdPricesContract"]("name", nature, name_of_the_daemon, {"buying_threshold": number, "selling_threshold": number})


## Daemon
Note that changing the files where the profiles are taken forbids the access to the profiles presented below.

### ColdWaterDaemon
This daemon actualizes the temperature of the water, in °C, available in the water pipes. It is necessary when a HotWaterTank is involved.

Its argument is the following:
* location: the place data represent
* filename: an optional parameter available if you want to use personalized data.


    subclasses_dictionary["Daemon"]["ColdWaterDaemon"]({"location": "your_location"}, "filename")

locations available: France.

### IndoorTemperatureDaemon
This daemon actualizes the indoor temperature, in °C, for each agent equipped with heating or cooling. Therefore, it is necessary when heating or cooling is involved.

It does not need any argument.


    subclasses_dictionary["Daemon"]["IndoorTemperatureDaemon"]()


### IrradiationDaemon
This daemon actualizes the total irradiation and the direct normal irradiation values, in Watt, in order to calculate the solar production. Therefore, it is necessary when PV panels or solar captors are involved.

Its argument is the following:
* location: the place data represent
* filename: an optional parameter available if you want to use personalized data.


    subclasses_dictionary["Daemon"]["IrradiationDaemon"]({"location": "your_location"}, "filename")

locations available: Pau, Lyon, Paris, Marseille, Nantes, Bordeaux, Montpellier, Beauvais, Rome, Madrid, Berlin, Londres, Athenes, Stockholm.

### LimitPricesDaemon
This daemon fixes limit prices for a nature of energy. It is necessary.

Its arguments are the following:
* the name of the nature
* limit buying price: the maximum price at which energy can be bought
* limit selling price: the minimum price at which energy can be sold


    subclasses_dictionary["Daemon"]["LimitPricesDaemon"]({"nature": nature.name, "limit_buying_price": number, "limit_selling_price": number}) 

### OutdoorTemperatureDaemon
This daemon actualizes the outdoor temperature in °C. It is necessary when heating or cooling is involved.

Its argument is the following:
* location: the place data represent
* filename: an optional parameter available if you want to use personalized data.


    subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"]({"location": "your_location"}, "filename")

locations available: Pau, Lyon, Paris, Marseille_averaged, Marseille_not_averaged, Nantes, Bordeaux, Montpellier, Beauvais, Londres, Berlin, Moscou, Rome, Madrid, Zaragoza, Berlin, Londres, Athenes, Stockholm.

### PriceManagerDaemon
This daemon manages the prices. The name of the daemon is used when instantiating contracts. The prices here are flat, i.e they are always the same.

Its arguments are the following:
* name: the name of the daemon
* nature: the nature of energy the daemon manages.
* buying_price: the price at which **the customer buys energy to the aggregator**
* selling_price: the price at which **the customer sells energy to the aggregator**


    subclasses_dictionary["Daemon"]["PriceManagerDaemon"](name, {"nature": your_nature.name, "buying_price": your_buying_price, "selling_price": your_selling_price})

### PriceManagerTOUDaemon
This daemon manages the prices. The name of the daemon is used when instantiating contracts. The prices here are Time-Of-Use, which means that there are .

Its arguments are the following:
* name: the name of the daemon
* nature: the nature of energy the daemon manages.
* buying_price: the prices at which **the customer buys energy to the aggregator**. It's a list where the first price is on-peak and the second is off-peak.
* selling_price: the price at which **the customer sells energy to the aggregator**. It's a list where the first price is on-peak and the second is off-peak.
* on-peak_hours: the hours range for on-peak. It is a list of list: each sub-list gives the starting hour and the end hour of the range. Thus, you can have several ranges applying on-peak tariffs.


    subclasses_dictionary["Daemon"]["PriceManagerTOUDaemon"]("name", {"nature": your_nature.name, "buying_price": [on_peak_price, off_peak_price], "selling_price": [on_peak_price, off_peak_price], "on-peak_hours": [[start_hour_of_range_1, end_hour_of_range_1], [start_hour_of_range_2, end_hour_of_range_2]]})
    
### PriceManagerRTPDaemon
This daemon manages the prices. The name of the daemon is used when instantiating contracts. The prices here are Real-Time pricing, which means that they change hour by hour.

Its arguments are the following:
* name: the name of the daemon
* location: the place data represent
* filename: an optional parameter available if you want to use personalized data.


    subclasses_dictionary["Daemon"]["PriceManagerRTPDaemon"]("name", {"location": "your_location"}, "filename")

locations available: France.

### SunPositionDaemon
This daemon actualizes the value of the sun position in the sky (height and azimut). It is necessary when CSP is present.

Its argument is the following:
* location: the place data represent
* filename: an optional parameter available if you want to use personalized data.


    subclasses_dictionary["Daemon"]["SunPositionDaemon"]({"location": "your_location"}, "filename")

locations available: Pau, Lyon, Paris, Marseille, Nantes, Bordeaux, Montpellier, Beauvais, Londres, Berlin, Moscou, Rome, Madrid, Zaragoza, Berlin, Londres, Athenes, Stockholm.

### ValidationDaemon
This daemon is here to check that some values in the catalog correspond to precalculated values.
If a difference is detected, reference and simulation values are displayed and a summary is made at the end of the test.

Its arguments are the following:
* name: the name of this daemon
* description: a description of what the daemon is checking
* reference values: a dictionary where the key is the one to be checked in the catalog and
* filename: the file where the results of the test are written
* tolerance: the maximum difference accepted between simulated values. It is necessary not to put 0 because of the numerical imprecision. We take 1E*-6 usually.


    subclasses_dictionary["Daemon"]["ValidationDaemon"]("your_name", {"description": description, "reference_values": {"key": [list of reference values]}, "filename": filename, "tolerance": number})

### WaterFlowDaemon
This daemon actualizes the value of water flow in a specific location for a river, in m3/s. It is necessary when a dam is involved.

Its argument is the following:
* location: the place data represent
* filename: an optional parameter available if you want to use personalized data.


    subclasses_dictionary["Daemon"]["WaterFlowDaemon"]({"location": "your_location"}, "filename")

locations available: GaveDePau_Pau, Seine_Paris, Garonne_Bordeaux, Loire_Nantes, Saone_Lyon.


### WindDaemon
This daemon actualizes the wind speed value, in m/s. It is necessary when a wind turbine is involved.

Its argument is the following:
* location: the place data represent
* filename: an optional parameter available if you want to use personalized data.


    subclasses_dictionary["Daemon"]["WindDaemon"]({"location": "your_location"}, "filename")

locations available: Pau, Lyon, Paris, Marseille, Marseille, Nantes, Bordeaux, Montpellier, Beauvais, Londres, Berlin, Moscou, Rome, Madrid, Berlin, Londres, Athenes, Stockholm.


## Datalogger

### AgentBalancesDatalogger
This datalogger records the money and energy flux for each agent.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.
* graph_options: [graph_options]() contain general options for tracing figures such as the type of the file and 


    subclasses_dictionary["Datalogger"]["AgentBalancesDatalogger"](integer or "global", graph_options)
    
### AggregatorBalancesDatalogger
This datalogger records the money and energy flux for each aggregator.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["AggregatorBalancesDatalogger"](integer or "global", graph_options)

### ContractBalancesDatalogger
This datalogger records the money and energy flux for each contract.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["ContractBalancesDatalogger"](integer or "global", graph_options)
    
### NatureBalancesDatalogger
This datalogger records the energy flux for each nature.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["NatureBalancesDatalogger"](integer or "global", graph_options)
    
### PeakToAverageDatalogger
This datalogger calculates the peak*to*average, i.e the difference between the peak and the mean consumption and production values, for each nature.

It takes no argument.


    subclasses_dictionary["Datalogger"]["PeakToAverageDatalogger"]()

### SelfSufficiencyDatalogger
This datalogger calculates the self*sufficiency values, i.e the proportion of consumption satisfied by the local production and the proportion of production absorbed by the local consumption, for each aggregator.

Its argument the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["SelfSufficiencyDatalogger"](integer or "global", graph_options)


## Device
Note that changing the files where the profiles are taken forbids the access to the profiles presented below.

### Background
This device represents a background.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Background"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"}, "filename")
    
"user" profiles available: single, family, ECOS.

"device" profiles available: single, family, ECOS_1, ECOS_2, ECOS_5.

### Charger
This device represents a charger.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Dishwasher"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"}, "filename")
    
"user" profiles available: default.

"device" profiles available: laptop_charger.

### ConcentratedSolarPowerPlantCylindroParabolic
This device represents a CSP cylindro-parabolic plant producing electricity.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* surface: the total surface covered by the receptor in m²
* irradiation_daemon: the [irradiation daemon]() manages the value of direct normal irradiation used by this device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() manages the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["ConcentratedSolarPowerPlantCylindroParabolicCSP"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"surface": number, "irradiation_daemon": irradiation_daemon, "outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"device" profiles available: oil, superheated_steam.


### ConcentratedSolarPowerPlantFresnel
This device represents a CSP Fresnel plant producing electricity.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* surface: the total surface covered by the receptor in m²
* irradiation_daemon: the [irradiation daemon]() managing the value of direct normal irradiation used by this device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() managing the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["ConcentratedSolarPowerPlantFresnel"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"surface": number, "irradiation_daemon": irradiation_daemon, "outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"device" profiles available: molten_salt, satured_steam, air1atm.


### ConcentratedSolarPowerPlantTower
This device represents a CSP tower plant producing electricity.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* surface: the total surface covered by the captors in m²
* irradiation_daemon: the [irradiation daemon]() managing the value of direct normal irradiation used by this device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() managing the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["ConcentratedSolarPowerPlantTower"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"surface": number, "irradiation_daemon": irradiation_daemon, "outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"device" profiles available: molten_salt, saturated_steam, air1atm.


### Cooling
This device represents a cooling.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() manages the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Cooling"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, {"outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")
    
"user" profiles available: residential.

"device" profiles available: house_elec, house_cold, apartment_elec, apartment_cold, apartment_cold_instant_consumption, grand_apartment_cold, grand_apartment_cold_instant_consumption.

### Dishwasher
This device represents a dishwasher.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Dishwasher"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, "filename")
    
"user" profiles available: single, family, ECOS_2, ECOS_5.

"device" profiles available: medium_consumption, ECOS.

### DomesticHeatPump
This device represents a heatpump with a static efficiency. It cannot produce cold, unlike the reversible heat pump.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() manages the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["DomesticHeatPump"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, {"outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"user" profiles available: house_elec.

"device" profiles available: residential.

### DomesticHeatPumpReversible
This device represents a reversible heat pump with a static efficiency.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() manages the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["DomesticHeatPumpReversible"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, {"outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"user" profiles available: house_elec.

"device" profiles available: residential.

### Dryer
This device represents a dryer.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Dryer"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, "filename")
    
"user" profiles available: single, family, ECOS_2, ECOS_5.

"device" profiles available: medium_consumption, ECOS.

### DummyCO2Device
This device represents a dummy device producing CO2. It has been created to test the implementation of CO2 in the code.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["DummyCO2Device"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, "filename")
    
"user" profiles available: dummy.

"device" profiles available: dummy_elec, dummy_heat.

### DummyProducer
This device represents a dummy producer. It can always produce whatever you want between 0 and its max power.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* max_power: the maximum power this production unit can reach, in kW. The code adapts this power to the time step of the run.
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["DummyProducer"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"max_power": power}, "filename")

"device" profiles available: ECOS.

### ElectricDam
This device represents a dam able to produce electricity, but not to store it.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* water_flow_daemon: the [water_flow_daemon]() manages the value of flow of water.
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["DomesticHeatPumpReversible"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"water_flow_daemon": water_flow_daemon}, "filename")

"device" profiles available: Pelton, Francis, Kaplan.


### *FuelCell, work in progress*
This device represents a fuel cell.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["FuelCell]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, "filename")

"device" profiles available: PEMFC, PEMFC_high, HT-PEMFC, SOFC, PAFC, MCFC.


### Heating
This device represents a heating.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() managing the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Heating"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, {"outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")
    
"user" profiles available: residential.

"device" profiles available: house_elec, house_heat, apartment_elec, apartment_heat, apartment_heat_instant_consumption, grand_apartment_heat, grand_apartment_heat_instant_consumption.

### HeatPump
This device represents an industrial heat pump. It serves as a [converter]().

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* upstream_aggregator: the aggregator furnishing energy when asked
* downstream_aggregator: the aggregator receiving energy
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.

    
    subclasses_dictionary["Device"]["FresnelSolarPlant"]("name", contract, agent, upstream_aggregator, downstream_aggregator, {"device": "technical_profile_name"}, "filename")

"device" profiles available: technical_data.

### HotWaterTank
This device represents a hot water tank.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* cold_water_temperature_daemon: the [cold_water temperature daemon]() managing the value of cold water temperature in the pipes used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["HotWaterTank"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, {"cold_water_temperature": cold_water_temperature_daemon}, "filename")
    
"user" profiles available: morning, ECOS_1, ECOS_5, family.

"device" profiles available: single, family, family_heat, 5_people_heat, 2_people_heat, 1_people_heat, 5_people_elec, 2_people_elec, 1_people_elec.
    
### InstantHotWaterTank
This device represents the instant profile of consumption of hot water (as an example, the moment when people take their shower). It uses the profiles of HotWaterTank.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* cold_water_temperature_daemon: the [cold_water temperature daemon]() managing the value of cold water temperature in the pipes used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["InstantHotWaterTank"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, {"cold_water_temperature": cold_water_temperature_daemon}, "filename")
    
"user" profiles available: morning, ECOS_1, ECOS_5, family.

"device" profiles available: single, family, family_heat, 5_people_heat, 2_people_heat, 1_people_heat, 5_people_elec, 2_people_elec, 1_people_elec.
    
## Methanizer
This device represents a methanizer.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Methanizer"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, "filename")

"device" profiles available: ECOS

## Photovoltaics
This device represents a PV with a static efficiency. It can represent both a single panel or an entire field, depending of the number of panels you indicated.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* panels: the number of panels. The surface of one panel can be found in the profile
* irradiation_daemon: the [irradiation daemon]() managing the value of total irradiation used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Photovoltaics"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"surface": number, "irradiation_daemon": irradiation_daemon}, "filename")

"device" profiles available: standard, standard_field.

## PhotovoltaicsAdvanced
This device represents a PV with a dynamic efficiency. It can represent both a single panel or an entire field, depending of the number of panels you indicated.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* panels: the number of panels. The surface of one panel can be found in the profile
* irradiation_daemon: the [irradiation daemon]() managing the value of total irradiation used by this device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() managing the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["PhotovoltaicsAdvanced"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"surface": number, "irradiation_daemon": irradiation_daemon, "outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"device" profiles available: standard, standard_field.

### Refrigerator
This device represents a refrigerator.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["Refrigerator"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, "filename")

"user" profiles available: refrigerator, freezer.

"device" profiles available: medium_consumption.


### SolarThermalCollector
This device represents a solar thermal collector. It can represent both a single panel or an entire field, depending of the number of panels you indicated.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* panels: the number of panels. The surface of one panel can be found in the profile
* irradiation_daemon: the [irradiation daemon]() managing the value of direct normal irradiation used by this device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() managing the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["SolarThermalCollector"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"panels": number, "irradiation_daemon": irradiation_daemon, "outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"device" profiles available: standard, standard_field.

   
### WashingMachine
This device represents a washing machine.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["WashingMachine"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "technical_profile_name"}, "filename")

"user" profiles available: single, family, ECOS_1, ECOS_2, ECOS_5.

"device" profiles available: medium_consumption, ECOS.

### WindTurbine
This device represents a wind turbine.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* wind_speed_daemon: the [wind_speed daemon]() managing the value of wind speed used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["WindTurbine"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"wind_speed_daemon": wind_speed_daemon}, "filename")

"device" profiles available: ECOS, ECOS_low, ECOS_high.

### WindTurbineAdvanced
This device represents a wind turbine.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* technical_profile_name: the profile corresponding to the technical characteristics of the device
* wind_speed_daemon: the [wind_speed daemon]() managing the value of wind speed used by this device
* outdoor_temperature_daemon: the [outdoor temperature daemon]() managing the value of outdoor temperature used by this device
* filename is an optional attribute allowing to change the file the different profiles are taken from.


    subclasses_dictionary["Device"]["WindTurbineAdvanced"]("name", contract, agent, aggregator, {"device": "technical_profile_name"}, {"wind_speed_daemon": wind_speed_daemon, "outdoor_temperature_daemon": outdoor_temperature_daemon}, "filename")

"device" profiles available: standard, ECOS_low, ECOS_high.





