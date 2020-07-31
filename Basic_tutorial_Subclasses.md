# Available Subclasses
In this file are detailed every subclass available in PEACEFULNESS, following the template.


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
    

## Daemon

### ColdWaterDaemon
This daemon actualizes the temperature of the water available in the water pipes. It is necessary when a HotWaterTank is involved.

Its argument is the following:
* location: the place data represent


    subclasses_dictionary["Daemon"]["ColdWaterDaemon"]({"location": "your_location"})

locations available:
* Pau

### IndoorTemperatureDaemon
This daemon actualizes indoor temperature for each agent equipped with heating or cooling. Therefore, it is necessary when heating or cooling is involved.

It does not need any argument.


    subclasses_dictionary["Daemon"]["IndoorTemperatureDaemon"]()


### IrradiationDaemon
This daemon actualizes the irradiation value in order to calculate the solar production. Therefore, it is necessary when PV panels or solar captors are involved.

Its argument is the following:
* location: the place data represent


    subclasses_dictionary["Daemon"]["IrradiationDaemon"]({"location": "your_location"})

locations available:
* Pau

### LimitPricesDaemon
This daemon fixes limit prices for a nature of energy. It is necessary.

Its arguments are the following:
* the name of the nature
* limit buying price: the maximum price at which energy can be bought
* limit selling price: the minimum price at which energy can be sold


    subclasses_dictionary["Daemon"]["LimitPricesDaemon"]({"nature": nature.name, "limit_buying_price": number, "limit_selling_price": number}) 

### OutdoorTemperatureDaemon
This daemon actualizes the outdoor temperature. It is necessary when heating or cooling is involved.

Its argument is the following:
* location: the place data represent


    subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"]({"location": "your_location"})

locations available:
* Pau

### PriceManagerDaemon
This daemon manages the prices. The name of the daemon is used when instantiating contracts. The prices here are flat, i.e they are always the same.

Its arguments are the following:
* name: the name of the daemon
* nature: the nature of energy the daemon manages.
* buying_price: the price at which **the customer buys energy to the aggregator**
* selling_price: the price at which **the customer sells energy to the aggregator**
* identifier: the keyword used during the definition of contracts.


    subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"](name, {"nature": your_nature.name, "buying_price": your_buying_price, "selling_price": your_selling_price, "identifier": your_identifier})

### PriceManagerTOUDaemon
This daemon manages the prices. The name of the daemon is used when instantiating contracts. The prices here are flat, i.e they are always the same.

Its arguments are the following:
* name: the name of the daemon
* nature: the nature of energy the daemon manages.
* buying_price: the price at which **the customer buys energy to the aggregator**
* selling_price: the price at which **the customer sells energy to the aggregator**
* identifier: the keyword used during the definition of contracts.


    subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"](name, {"nature": your_nature.name, "buying_price": your_buying_price, "selling_price": your_selling_price, "identifier": your_identifier})
    
### PriceManagerRTPDaemon
This daemon manages the prices. The name of the daemon is used when instantiating contracts. The prices here are flat, i.e they are always the same.

Its arguments are the following:
* name: the name of the daemon
* nature: the nature of energy the daemon manages.
* buying_price: the price at which **the customer buys energy to the aggregator**
* selling_price: the price at which **the customer sells energy to the aggregator**
* identifier: the keyword used during the definition of contracts.


    subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"](name, {"nature": your_nature.name, "buying_price": your_buying_price, "selling_price": your_selling_price, "identifier": your_identifier})
    
### ValidationDaemon
This daemon is here to check that some values in the catalog correspond to precalculated values.
If a difference is detected, reference and simulation values are displayed and a summary is made at the end of the test.

Its arguments are the following:
* name: the name of this daemon
* description: a description of what the daemon is checking
* reference values: a dictionary where the key is the one to be checked in the catalog and
* filename: the file where the results of the test are written
* tolerance: the maximum difference accepted between simulated values. It is necessary not to put 0 because of the . We take 1E*6 usually.


    subclasses_dictionary["Daemon"]["ValidationDaemon"]("your_name", {"description": description, "reference_values": {"key": [list of reference values]}, "filename": filename, "tolerance": number})

### WindDaemon
This daemon actualizes the wind speed. It is necessary when a wind turbine is involved.

Its argument is the following:
* location: the place data represent


    subclasses_dictionary["Daemon"]["WindDaemon"]({"location": "your_location"})

locations available:
* Pau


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


## Datalogger

### AgentBalancesDatalogger
This datalogger records the money and energy flux for each agent.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["AgentBalancesDatalogger"](integer or "global")
    
### AggregatorBalancesDatalogger
This datalogger records the money and energy flux for each aggregator.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["AggregatorBalancesDatalogger"](integer or "global")

### ContractBalancesDatalogger
This datalogger records the money and energy flux for each contract.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["ContractBalancesDatalogger"](integer or "global")
    
### NatureBalancesDatalogger
This datalogger records the energy flux for each nature.

Its argument is the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["NatureBalancesDatalogger"](integer or "global")
    
### PeakToAverageDatalogger
This datalogger calculates the peak*to*average, i.e the difference between the peak and the mean consumption and production values, for each nature.

It takes no argument.


    subclasses_dictionary["Datalogger"]["PeakToAverageDatalogger"]()

### SelfSufficiencyDatalogger
This datalogger calculates the self*sufficiency values, i.e the proportion of consumption satisfied by the local production and the proportion of production absorbed by the local consumption, for each aggregator.

Its argument the following:
* period: the frequency at which the data is saved. It is made each turn if nothing is specified. If you put "global" instead of an integer, you will get only final values: minimum, maximum, mean, sum.


    subclasses_dictionary["Datalogger"]["SelfSufficiencyDatalogger"]()


## Device

### Background
This device represents a background.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["Background"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"})
    
"user" profiles available:

"device" profiles available:

### Charger
This device represents a charger.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["Dishwasher"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"})
    
"user" profiles available:

"device" profiles available:

### Cooling
This device represents a cooling.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* location: the place where this device is installed. It must correspond to a location updated by an [outdoor temperature daemon]()


    subclasses_dictionary["Device"]["Cooling"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"}, {"location": "your_location"})
    
"user" profiles available:

"device" profiles available:

### Dishwasher
This device represents a dishwasher.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["Dishwasher"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"})
    
"user" profiles available:

"device" profiles available:

### Dryer
This device represents a dryer.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["Dryer"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"})
    
"user" profiles available:

"device" profiles available:

### DummyCO2Device
This device represents a dummy device producing CO2. It has been created to test the implementation of CO2 in the code.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["Dryer"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"})
    
"user" profiles available:

"device" profiles available:

### DummyProducer
This device represents a dummy producer. It can always produce whatever you want between 0 and its max power.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["DummyProducer"]("name", contract, agent, aggregator, {"device": "usage_profile_name"})

"device" profiles available:

### Heating
This device represents a heating.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* location: the place where this device is installed. It must correspond to a location updated by an [outdoor temperature daemon]()


    subclasses_dictionary["Device"]["Heating"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"}, {"location": "your_location"})
    
"user" profiles available:

"device" profiles available:

### HeatPump


### HotWaterTank
This device represents a hot water tank.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* location: the place where this device is installed. It must correspond to a location updated by a [cold water daemon]()


    subclasses_dictionary["Device"]["HotWaterTank"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"}, {"location": "your_location"})
    
"user" profiles available:

"device" profiles available:
    
### InstantHotWaterTank
This device represents the instant profile of consumption of hot water (as an example, the moment when people take their shower).

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* location: the place where this device is installed. It must correspond to a location updated by a [cold water daemon]()


    subclasses_dictionary["Device"]["InstantHotWaterTank"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"}, {"location": "your_location"})
    
"user" profiles available:

"device" profiles available:
    
## Methanizer
This device represents a methanizer.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["Methanizer"]("name", contract, agent, aggregator, {"device": "usage_profile_name"})

"device" profiles available:

## PV
This device represents a PV. It can represent both a single panel or an entire field, depending of the surface you indicated.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* surface: the total surface covered by the panel(s) in m²
* location: the place where this device is installed. It must correspond to a location updated by an [irradiation daemon]()


    subclasses_dictionary["Device"]["PV"]("name", contract, agent, aggregator, {"device": "usage_profile_name"}, {"surface": number, "location": "your_location"})

"device" profiles available:

### Refrigerator
This device represents a refrigerator.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["Refrigerator"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"})

"user" profiles available:

"device" profiles available:

### SolarThermalCollector
This device represents a solar thermal collector. It can represent both a single panel or an entire field, depending of the surface you indicated.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* surface: the total surface covered by the panel(s)
* location: the place where this device is installed. It must correspond to a location updated by an [irradiation daemon]()


    subclasses_dictionary["Device"]["SolarThermalCollector"]("name", contract, agent, aggregator, {"device": "usage_profile_name"}, {"surface": number, "location": "your_location"})

"device" profiles available:
    
### WashingMachine
This device represents a washing machine.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* user_profile_name: the profile corresponding to the user habits
* usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["WashingMachine"]("name", contract, agent, aggregator, {"user": "user_profile_name", "device": "usage_profile_name"}, {"location": "your_location"})

"user" profiles available:

"device" profiles available:

### WindTurbine
This device represents a wind turbine.

Its arguments are the following:
* name: the name of the device
* contract: the contract attached to this device
* agent: the owner of this device
* aggregator: the aggregator responsible for this device
* usage_profile_name: the profile corresponding to the technical characteristics of the device
* location: the place where this device is installed. It must correspond to a location updated by a [wind daemon]()


    subclasses_dictionary["Device"]["WindTurbine"]("name", contract, agent, aggregator, {"device": "usage_profile_name"}, {"location": "your_location"})

"device" profiles available:
* ECOS: a profile used for the ECOS conference. Its max power is 1500 kW.
* ECOS_low: a profile used for the ECOS conference. Its max power is 2000 kW.
* ECOS_high: a profile used for the ECOS conference. Its max power is 6000 kW.



