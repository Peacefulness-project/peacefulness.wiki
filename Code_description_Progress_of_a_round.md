# Progress of a round

## General Philosophy
![General algorithm](https://user-images.githubusercontent.com/45936732/75155086-84a8c380-570f-11ea-9237-b30506e95692.png)

## code

### Beginning
The first thing to do is to reinitialize all the values of the catalog, especially the balances.

            # reinitialization of values in the catalog
            # these values are, globally, the money and energy balances
            for supervisor in self._catalog.supervisors.values():
                supervisor.reinitialize()

            for nature in self._catalog.natures.values():
                nature.reinitialize()

            for contract in self._catalog.contracts.values():
                contract.reinitialize()

            for agent in self._catalog.agents.values():
                agent.reinitialize()

            for cluster in self._catalog.clusters.values():
                cluster.reinitialize()

            for device in self._catalog.devices.values():
                device.reinitialize()

Then, devices "update" themselves: they compute which quantities they want and then publish it in the catalog.

            # devices publish the quantities they are interested in (both in demand and in offer)
            for device in self._catalog.devices.values():
                device.update()

### Calculus
First comes the ascendant phase. During this phase, world will ask every cluster without a superior to make energy balances (but not to take any decisions).

These first-rank clusters call their subclusters, who call their sublcusters an so on. These subclusters gather the quantities available to sell and to buy and have the possibility to ask their direct superior for energy (to buy or to sell).

            # ascendant phase: balances with local energy and formulation of needs (both in demand and in offer)
            for cluster in self._catalog.exchange_nodes:  # clusters make local balances and then publish their needs (both in demand and in offer)
                cluster.ask()  # recursive function to make sure all clusters are reached

Then comes the descendant phase. During this phase, world will ask every cluster without a superior to distribute the energy. 

These first-rank clusters distribute energy among their devices and their subclusters. Once they have been served, subclusters distribute energy among their own subclusters and devices and so on.

            # descendant phase: balances with remote energy
            for cluster in self._catalog.exchange_nodes:  # clusters distribute the energy they exchanged with outside
                cluster.distribute()  # recursive function to make sure all clusters are reached

### End
First, devices "react" to the decisions taken by their cluster. Essentially, they update the quantities they have been served, send their effort to the agent and prepare them for the next round accordingly to what they received (especially when they have not fully received what they asked).

            # devices update their state according to the quantity of energy received/given
            for device in self._catalog.devices.values():
                device.react()

Then, results are exported by dataloggers. Basically, they write the data they are interested in files.

            # data exporting
            for datalogger in self._catalog.dataloggers.values():
                datalogger.launch()

Next, daemons do all the things that nobody else do: updating the meteorological data, modifying some prices, etc.

            # daemons activation
            for daemon in self._catalog.daemons.values():
                daemon.launch()

Finally, both the "simulation_time" (number of time steps elapsed) and the "physical_time" (the real date) are updated.

            # time update
            self._update_time()