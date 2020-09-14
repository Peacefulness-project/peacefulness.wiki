# Communication between devices, aggregators and contracts.
## Presentation
Each turn, information are exchanged between devices, contracts and aggregators. This communication is made through **messages**. There are two types of messages: one for the ascendant phase (when balances are made) and one for the descendant phase (when decisions are taken), see [this page]() for more information.

TODO: rajouter 2 images pour illustrer le process en phase ascendante et en phase descendante.

## Adding more information
It is possible to add information to the message. There are two interests for doing that. First, it allows to make refined balances: e.g, measuring the CO2 emitted by such or such technology. Second, if relevant [strategies](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy) are written, it offers new criteria for decision-making: e.g, favouring the producers being the most curtailed before.

The following method of world is used to add more information to the message:

    world.complete_message(additional_element, default_value)

*later: extensive description of how to complete the message, with modifications to devices, strategies, etc.*
