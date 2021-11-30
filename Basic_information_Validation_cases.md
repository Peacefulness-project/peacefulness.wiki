# Validation cases
Validation cases are designed to test the different features of PEACEFULNESS. Each case is about one feature and checks that numerical values calculated during the run correspond to reference values.
Most of them are a replication of a simple situation, where the feature tested is the only element changing. As an example, the case testing the tariffs is made of several identical devices, differentiated only by the tariffs practiced by their contracts.


## Agents
This case checks that, when one agents owns another, balances are reported correctly.
Two agents are created with an identical background device. One of these agents, called the superior agent, is the owner of the other. Then, this superior agent consumes twice the quantity ot the inferior agent.

## Complex contracts
This case checks that complex contracts behave as they should. 

Currently, only one contract is tested:
 - curtailment ramp contract: curtailment contract stores the effort already sustained by the agent to gie him refunds. The amounts of refund increases with effort but decreases along time. The first contract is tested without degradation (to check the increasing effort effect) when the second one is tested with.

## Contracts flexibility
This case checks that all the different flexibility options for the contract work well. Several dishwashers are created, only differentiated by their contracts.

Currently, there are 3 different flexibility options:
- egoist: demands must be satisfied by the aggregator
- cooperative: demands can be reported or partially adjusted
- curtailment: demands can always be denied by the aggregator

The dishwasher with an egoist contract is served as soon as its demand is expressed
The dishwasher with a cooperative contract is served at the last moment.
The dishwasher with a curtailment contract is never served.


## Contracts tariffs
This case checks that all the different tariffs options for the contract work well. Several background devices are created, only differentiated by their tariffs.

Currently, there are 3 different tariffs:
- flat: the price never changes
- TOU: there are two different prices, one for off-peak period and one for on-peak period
- RTP: prices change each round

All the background devices consume the same amount of energy. 
The background device with a flat price always pays 10c its energy.
The background device with a TOU prices pays 10c from 23 to 7 and 20c from 7 to 23.
The background device with a flat price never pays its energy the same price.


## Complex converters



## Simple converters
This case checks that converters are working well. There are two aggregators, one electrical and one "heat". There is a background device wanting to consume heat. One converter is placed between the electrical and the heat aggregators and is the only thing able to supply the background device.

Then, the converter must produce exactly the amount of heat consumed by the background device on the heat aggregator side. On the electrical side, the converter must consume 3.6 (its efficiency) less.


## Devices
This case checks that the different devices work well. Several devices are created, each with their own mechanics and are considered representative of all the devices available in PEACEFULNESS, except for storage and conversion devices.

Currently, there are 6 devices tested:
- background: this device asks a fixed quantity of energy defined in its user profiles.
- heating: this device is supposed to maintain the indoor temperature of an agent between two values for some hours defined in its profile.
- dishwasher: this device asks for some energy in a range of time defined by its profile, as long as it has not been satisfied. The amount of energy and the duration needed to satisfy the need  of the device are also defined in its profile.
- PV: this device produces an amount of energy given by the irradiation it receives.
- hot water tank: this device asks for a quantity of energy defined in its profile. This quantity must be delivered before a given round, but is indifferent to the moment the energy has been delivered.
- wind turbine: 

All the devices are supposed to consume/produce everything they want.


## Distribution strategy
This case checks that all the different distribution strategies work well (reminder: distribution strategies are the rules applied by strategies when it is not possible to everyone). Several aggregators are created, only differentiated by their distribution strategy. Especially, they are all applying an autarky strategy and manage one production unit which is unsufficient to satisfy everyone. Therefore, the strategy will have to choose whose demand it will satisfy.

In each aggregator, 3 different hot water tanks are available:
- the first asks for energy earlier than the other and thus is more urgent
- the second asks for energy at a higher rate than the others
- the third asks for more energy

Currently, there are 4 different distribution strategies:
- emergency: devices are served by decreasing emergency
- price: devices are served by decreasing price
- quantity: devices are served by decreasing quantity asked or proposed
- partial: devices receive an equivalent amount of energy in terms of proportion satisfied
 
In the aggregator based on emergency, the first device is served in priority.
In the aggregator based on price, the second device is served in priority.
In the aggregator based on quantity, the third device is served in priority.
In the aggregator based on a partial satisfaction, all the devices are served partially at the same time.


## Exchange strategy
This case checks that all the different exchange strategies work well (reminder: exchange strategies are the rules applied by the strategy concerning the exchanges it may consider with outside). Several aggregators are created, only differentiated by their exchange strategy. Especially, they are all applying an autarky strategy and manage one production unit which is unsufficient to satisfy everyone. Therefore, the strategy will have to choose whose demand it will satisfy.

In each aggregator, 3 different hot water tanks are available:
- the first has a BAU contract, it must be always satisfied
- the second has a cooperative contract, it accepts to furnish light efforts (such as being reported)
- the third has a curtailment contract, it accepts that all its demands can be refused

Currently, there are 3 different distribution strategies:
- light autarky: exchange with outside are made only if urgent demands cannot be satisfied.
- autarky: no exchange is never made with outside, even if urgent demands cannot be satisfied
- always satisfied: devices are always served. It supposes the existence of an upper level aggregator able to deliver/accept enough energy.

In the aggregator applying light autarky, the minimum demands are always satisfied, but not the others.
In the aggregator applying autarky, it happens that even minimum demands are not satisfied.
In the aggregator applying always satisfied, all the devices are fully satisfied.


## Natures
This case checks that natures work equally. Several background devices are created, being all similar except for the nature of energy they consume.

Three natures are tested:
- LVE: low voltage electricity, used in the domestic devices relying on electricity
- LTH: low temperature heat, used in domestic devices relying on heat
- LPG: low pressure gas, used in domestic devices relying on gas

As natures should not behave differently, all the devices must consume the same amount of energy.

## Storage
This case checks that different storage technologies work well. For each technology, situations are checked: one with and one without degradation other energy stored along the time.

For the moment, 2 technologies are tested:
- batteries
- sensible heat storage

## Subaggregators
This case checks that aggregators and devices are treated similarly by strategies.

Two background devices are created, one managed directly by the superior aggregator, the other managed by the inferior aggregator. This inferior aggregator is manged by the superior aggregator.

Two agents are created with an identical background device. One of these agents, called the superior agent, is the owner of the other. Then, this superior agent consumes twice the quantity ot the inferior agent.


## User profiles
This case checks that the different user profiles are working well.



