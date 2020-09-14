# Third exercise: daemons
### cases/Tutorial/BasicTutorial/exercises/Tutorial_3_Daemons.py

### explanation
The third step is to create [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes_Daemon). Roughly, daemons are here to update values not managed by other objects, like the irradiation, the price of energy or the indoor temperature of buildings. Most daemons do not need to be always created, but are required by other objects: as an example, a daemon in charge of the wind speed is not useful as long as no wind turbine is created.

To each category of daemon corresponds a subclass. As an example, a daemon managing irradiation belongs to the subclass "IrradiationDaemon". Concretely, it means that, unlike natures, daemons are not created like this `Daemon(arguments)` but like this `subclasses_dictionary["Daemon"]["NameOfTheDaemonSubclass"](arguments)`. For daemons, arguments are very diverse.

We are using subclasses for other objects of the code like strategies, contracts, devices and dataloggers. All the subclasses used in the code are presented [there](https://github.com/GAP4HS3/code-one/wiki/Basic_information_Subclasses).


### task
This exercise requires you to write 9 lines:
* create a daemon as a price manager with flat price (the standard case), called "heat_prices" and concerning the low temperature heat nature. Buying energy costs 12 c/kWh and energy sold is paid 10 c/kWh.

* create a daemon as a price manager with TOU prices, called "elec_prices" and concerning the low voltage electricity nature. Buying energy during on-peak hours costs 17 c/kWh and costs 12 c/kWh during off-peak hours. Energy sold is always paid 15 c/kWh. On-peak hours are from 6h to 12h and from 13h to 23h.

* create a daemons as a limit price manager for low voltage electricity. The price must be between 10 and 20 c/kWh.

* create a daemons as a limit price manager for low temperature heat. The price must be between 8 and 14 c/kWh.

* create a daemon whose role is to manage the indoor temperature.

* create a daemon whose role is to manage the outdoor temperature. It is located in "Pau".

* create a daemon whose role is to manage the cold water temperature of the water grid. It is located in "Pau".

* create a daemon whose role is to manage the irradiation. It is located in "Pau".

* create a daemon whose role is to manage the wind. It is located in "Pau".


* create a daemon whose role is to manage the wind. It is located in "Pau".

* create a daemon whose role is to manage the water flow of a river. It is located in "GaveDePau_Pau".

* create a daemon whose role is to manage the cold water temperature. It is located in "France".


### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_2_Natures)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_4_Strategies)
