# eigth exercise: devices
### cases/Tutorial/BasicTutorial/exercises/Tutorial_8_Devices.py

### explanation
The eigth step is to create [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device). Devices are objects consuming or producing energy. Creating a device require many different things: a name, a [contract](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract), an [agent](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent), an [aggregator](https://github.com/GAP4HS3/code-one/wiki/Classes_Aggregator), one or several profiles and sometimes additional parameters.\
Profiles define the characteristics of the device. It is a dictionary containing usually 2 profiles. The first, "user", represents the habits of the owner: when they use their dishwasher, what are their temperature for heating, etc. The second, "device", represent the technical chararacteristics: how much consumes the dishwasher and what is the efficiency of the heating, etc. Devices representing producers (PV, wind turbine, etc.) need only the "device" profile. Some devices also need additional parameters, like their location.\
Like [daemons](https://github.com/GAP4HS3/code-one/wiki/Classes_Daemon), [strategies](https://github.com/GAP4HS3/code-one/wiki/Classes_Strategy) and [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract), each type of device has its own subclass. Therefore, creating a device is usually done like this for a consumer `subclasses_dictionary["Device"]["NameOfTheDeviceSubclass"]("name", contract, agent, aggregator, {"user": "profile_name" "device": "profile_name"}, {"parameter": value_of_the_prameter})` and like this for a producer `subclasses_dictionary["Device"]["NameOfTheDeviceSubclass"]("name", contract, agent, aggregator, {"device": "profile_name"}, {"parameter": value_of_the_parameter})`, parameters being additional information some device subclasses need..

### task
This exercise requires you to write 6 lines:
* create a device of 'Photovoltaics' type, called "PV_field". Its contract is an "EgoistContract" contract for the low voltage electricity nature, owned by the agent "producer" and supervised by the aggregator "aggregator_elec". Its technical profile is "standard_field", its surface is 1000 m2 and it is located is "Pau".

* create a device of 'WindTurbine' type, called "wind_turbine". Its contract is a "CurtailmentContract" for the low voltage electricity nature, owned by the agent "producer" and supervised by the aggregator "aggregator_elec". Its technical profile is "standard" and it is located is "Pau".

* create a device of 'Background' type, called "background". Its contract is an "EgoistContract" contract for the low voltage electricity nature, owned by the agent "consumer" and supervised by the aggregator "aggregator_elec". Its user profile is "family" and its technical profile is "family".

* create a device of 'Dishwasher' type, called "dishwasher". Its contract is an "EgoistContract" contract for the low voltage electricity nature, owned by the agent "consumer" and supervised by the aggregator "aggregator_elec". Its user profile is "family" and its technical profile is "medium_consumption".

* create a device of 'HotWaterTank' type, called "hot_water_tank". Its contract is a "CooperativeContract" for the low temperature heat nature, owned by the agent "consumer" and supervised by the aggregator "aggregator_heat". Its user profile is "family" and its technical profile is "family_heat".

* create a device of 'Heating' type, called "heating". Its contract is a "CooperativeContract" for the low temperature heat nature, owned by the agent "consumer", and supervised by the aggregator "aggregator_heat". Its user profile is "residential", its technical profile is "house_heat", it is located is "Pau" and its initial temperature is 15°C.


### [Previous exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_7_Aggregators)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_9_Automated_generation)
