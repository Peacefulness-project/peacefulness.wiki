# PEACEFULNESS Method

## General Description
The principle of PEACEFULNESS is the following: [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device) send a message to their [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract) containing their demand or proposal of energy. Contracts add prices and DLC constraints and then transmit the completed message to the relevant [aggregator](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator). These aggregators can depend themselves on another aggregator. In this case, subaggregators behave like devices and send exactly the same kind of message: they ask or propose energy and send this message to their contracts.

![global](https://user-images.githubusercontent.com/45936732/140572786-89bcf9f8-aecc-445a-a625-d2da3574be01.png)

The top-levels aggregators distribute energy among the deices and aggregators they have in charge. These aggregators, then, do the same with the entities they are responsible of.


## Messages 
As said before, information are exchanged between devices, contracts and aggregators through **messages**. There are two types of messages: one for the ascendant phase (when balances are made) and one for the descendant phase.

### Ascendant phase message
    
    {"energy_minimum": 0, "energy_nominal": 0, "energy_maximum": 0, "price": None}
 
Energy minimum and maximum represent respectively the energy the aggregator has to serve you and the maximum energy you accept. Energy nominal represent either the wanted quantity of energy (for space heating, as example) either the emergency of the need (for a dishwasher, as example). It is important to notice that a positive value for the 3 different energies means that you want to consume when a negative value means you want to produce. For the storage devices, the device initially proposes a negative minimum (discharge) and a positive maximum (charge): the contract chooses between in function of the situation. Last, the price is set by the contract as explained above.

### Descendant phase message:

    {"quantity": 0, "price": 0}

Here, the quantity corresponds to the proportion of energy served. The device can deduce from this value if it has been served or not and adjust its demand/proposal of energy for the next round.

### Adding more information to the message
It is possible to add information to the message. There are two interests for doing that. First, it allows to make refined balances: e.g, measuring the CO2 emitted by such or such technology. Second, if relevant [strategies](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy) are written, it offers new criteria for decision-making: e.g, favouring the less pollutant producers, for example.

The following method of world is used to add more information to the message:

    world.complete_message(additional_element, default_value)

## Code perspective
This subsection presents the code corresponding to the main loop.

### Beginning
The first thing to do is to reinitialize all the values of the catalog, especially the balances.

            # ###########################
            # Beginning of the turn
            # ###########################

            print(f"iteration {self._catalog.get('simulation_time')}")

            # reinitialization of values in the catalog
            # these values are, globally, the money and energy balances

            for nature in self._catalog.natures.values():
                nature.reinitialize()

            for strategy in self._catalog.strategies.values():
                strategy.reinitialize()

            for agent in self._catalog.agents.values():
                agent.reinitialize()

            for contract in self._catalog.contracts.values():
                contract.reinitialize()

            for aggregator in self._catalog.aggregators.values():
                aggregator.reinitialize()

Then, devices "update" themselves: they compute which quantities they want and then publish it in the catalog.

            for device in self._catalog.devices.values():
                device.reinitialize()
                device.update()  # devices publish the quantities they are interested in (both in demand and in offer)

Last, a flag is reinitialized: it serves to indicate if there are conflicting decisions due to multi-energy devices. If there are, the decision for the main energy indicated at the creation of such devices is set as the correct one.

            self._catalog.set("incompatibility", False)  # the flag indicating if a second round of decision is needed due to multi-energy devices

### Calculus
First comes the ascendant phase. During this phase, world will ask every aggregator without a superior to make energy balances (but not to take any decisions). These first-rank aggregators call their subaggregators, who call their subaggregators and so on. These subaggregators gather the quantities available to sell and to buy and have the possibility to ask their direct superior for energy (to buy or to sell).

            # ###########################
            # Calculus phase
            # ###########################

            # ascendant phase: balances with local energy and formulation of needs (both in demand and in offer)
            for aggregator in independent_aggregators_list:  # aggregators are called according to the predefined order
                aggregator.ask()  # aggregators make local balances and then publish their needs (both in demand and in offer)
                # the method is recursive


Then comes the descendant phase. During this phase, world will ask every aggregator without a superior to distribute the energy. These first-rank aggregators distribute energy among their devices and their subaggregators. Once they have been served, subaggregators distribute energy among their own subaggregators and devices and so on.

            # descendant phase: balances with remote energy
            for aggregator in independent_aggregators_list:  # aggregators are called according to the predefined order
                aggregator.distribute()  # aggregators make local balances and then publish their needs (both in demand and in offer)
                # the method is recursive


            # multi-energy devices management
            # as multi-energy devices state depends on different aggreators, a second round of distribution is performed in case of an incompability

            # multi-energy devices update their balances first and correct potential incompatibilities
            for device in self._catalog.devices.values():
                device.second_update()

            # aggregators then check if everything is fine and correct potential problems
            for aggregator in independent_aggregators_list:
                aggregator.check()
                # the method is recursive

### End
First, devices "react" to the decisions taken by their aggregator. Essentially, they update the quantities they have been served, send their effort to the agent and prepare them for the next round accordingly to what they received (especially when they have not fully received what they asked). They are also in charge of making money and energy balances for themselves and for the agents, the contracts and the nature.

            # ###########################
            # End of the turn
            # ###########################

            # devices update their state according to the quantity of energy received/given
            for device in self._catalog.devices.values():
                device.react()
                device.make_balances()

Aggregator make balances of money and energy only for themselves. A recursive function is used as the balances of an aggregator is composed of all the devices AND the aggregators they have in charge. Thus, be careful when summing several aggregators' balances.

            # balance phase at the aggregator level
            for aggregator in independent_aggregators_list:  # aggregators are called according to the predefined order
                aggregator.make_balances()  # aggregators make local balances and then publish their needs (both in demand and in offer)
                # the method is recursive

The agents under the responsibility of another agent has also to report their balances to it. Like the aggregators, the function used is recursive and some precautions are necessary when summing agents' balances.

            # agent report what happened to their potential owner (i.e to another agent)
            for agent in independent_agents_list:
                agent.report()

Then, results are exported by dataloggers. Basically, they write the data they are interested in files.

            # data exporting
            for datalogger in self._catalog.dataloggers.values():
                datalogger.launch()


Finally, both the "simulation_time" (number of time steps elapsed) and the "physical_time" (the real date) are updated.
            
            # time update
            self._update_time()

Next, daemons do all the things that nobody else do: updating the meteorological data, modifying some prices, etc. They are updated after the time, as the updated data will be used during the next round.

            # daemons activation
            for daemon in self._catalog.daemons.values():
                daemon.launch()






