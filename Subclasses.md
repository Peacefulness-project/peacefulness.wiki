# Available Subclasses
In this file are detailed every subclass available in PEACEFULNESS, following the template.


### Template
A description of the subclass.

A list of the expected arguments expected to instantiate this subclass.
    
    subclasses_dictionary["ClassName"]["SubclassName"](arguments)
    
When arguments are related to some datafiles, a list of the accepted arguments is given.



## Contract

### FlatCooperativeContract

### FlatCurtailmentContract
This contract proposes a flat tariff (_i.e_ that is always the same), and where it is possible to be curtailed.

Its arguments are the following:
- name: the name of the contract
- nature: the nature of the energy managed by the contract
- identifier: a keyword passed later to a daemon managing the prices relevant to this contract


    subclasses_dictionary["Contract"]["FlatCurtailmentContract"]("name", nature, "identifier")

### FlatEgoistContract
This contract proposes a flat tariff (_i.e_ that is always the same), and where customers always get what they desire.

Its arguments are the following:
- name: the name of the contract
- nature: the nature of the energy managed by the contract
- identifier: a keyword passed later to a daemon managing the prices relevant to this contract


    subclasses_dictionary["Contract"]["FlatEgoistContract"]("name", nature, "identifier")

### TOUCompensationContract

### TOUCooperativeContract

### TOUEgoistContract



## Daemon

### ColdWaterDaemon
This daemon actualizes the temperature of the water available in the water pipes. It is necessary when a HotWaterTank is involved.

Its argument is the following:
- location: the place data represent


    subclasses_dictionary["Daemon"]["ColdWaterDaemon"]({"location": "your_location"})

locations available:
- Pau

### GridPricesDaemon

### IndoorTemperatureDaemon
This daemon actualizes indoor temperature for each agent equipped with heating or cooling. Therefore, it is necessary when heating or cooling is involved.

It does not need any argument.

    subclasses_dictionary["Daemon"]["IndoorTemperatureDaemon"]()


### IrradiationDaemon

### OutdoorTemperatureDaemon
This daemon actualizes the outdoor temperature. It is necessary when heating or cooling is involved.

Its argument is the following:
- location: the place data represent


    subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"]({"location": "your_location"})

locations available:
- Pau

### PriceManagerDaemon
This daemon manages the prices associated with an identifier. This identifier is the string used when instantiating contracts. The prices here are flat, i.e they are always the same.

Its arguments are the following:
- period: tu mets 1, je viens de le virer dans le code
- nature: the nature of energy the daemon manages.
- buying_price: the price at which **the customer buys energy to the aggregator**
- selling_price: the price at which **the customer sells energy to the aggregator**
- identifier: the keyword used during the definition of contracts.


    subclasses_dictionary["Daemon"]["OutdoorTemperatureDaemon"](period, {"nature": your_nature.name, "buying_price": your_buying_price, "selling_price": your_selling_price, "identifier": your_identifier})

### PriceManagerTOUDaemon

### ValidationDaemon

### WindDaemon
This daemon actualizes the wind speed. It is necessary when a wind turbine is involved.

Its argument is the following:
- location: the place data represent


    subclasses_dictionary["Daemon"]["WindDaemon"]({"location": "your_location"})

locations available:
- Pau



## Datalogger

### AgentBalanceDatalogger

### AggregatorBalanceDatalogger
This datalogger saves the money and energy flux for each aggregator.

Its argument is the following:
- period: the frequency at which the data is saved. It is made each turn if nothing is specified.


    subclasses_dictionary["Datalogger"]["AggregatorBalanceDatalogger"](period)

### ContractBalanceDatalogger

### NatureBalanceDatalogger



## Device

### Background

### Charger

### Cooling

### Dishwasher

### Dryer

### Heating

### HotWaterTank

### Refrigerator

### SolarThermalCollector

### WashingMachine

### WindTurbine
This device represents a wind turbine.

Its arguments are the following:
- name: the name of the device
- contract: the contract attached to this device
- agent: the owner of this device
- aggregator: the aggregator responsible for this device
- user_profile_name: the profile corresponding to the user habits
- usage_profile_name: the profile corresponding to the technical characteristics of the device


    subclasses_dictionary["Device"]["WindTurbine"]("name", contract, agent, aggregator, "user_profile_name", "usage_profile_name")

user_profile_name available:
- ECOS: a profile used for the ECOS conference. It is located in Pau.

usage_profile_name available:
- ECOS: a profile used for the ECOS conference. Its max power is 1500 kW.
- ECOS_low: a profile used for the ECOS conference. Its max power is 2000 kW.
- ECOS_high: a profile used for the ECOS conference. Its max power is 6000 kW.


## Strategy

### AlwaysSatisfied

### AutarkyEmergency
This strategy always refuses to exchange with outside. It distributes energy by decreasing emergency of the need.

It does not need any argument.

    subclasses_dictionary["Strategy"]["AutarkyEmergency"]()

### AutarkyPartial

### AutarkyRevenues

### Grid

### LightAutarkyEmergency

### SubaggregatorHeatEmergency

### SubaggregatorHeatPartial

### SubaggregatorHeatRevenues

### WhenProfitable

### WhenProfitableEmergency

### WhenProfitablePartial

### WhenProfitableRevenues