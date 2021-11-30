# Agent Generation

## Introduction
As PEACEFULNESS is intended to simulate several thousands of dwellings, a constructor able to create several dwellings in a row is available.

Each dwelling is equivalent to an [agent](https://github.com/GAP4HS3/code-one/wiki/Classes_Agent). Each "basic" agent is described in a dedicated file under the JSON format. This description indicates which and how much [devices](https://github.com/GAP4HS3/code-one/wiki/Classes_Device) the agent owns with their characteristics and their [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes_Contract).

## Using pre-defined templates
The following line is required to use a template:

    world.agent_generation("root_name", quantity, "relative/path", [aggregators], {"nature_name": price_manager_daemon}, {"daemon_name": daemon})


## Creating a template
A template is composed of three parts.

"template name" will serve as a root for all the agents and the devices created. The Xth agent will be called "template_name_X" and the device Yth of this agent "template_name_X_device_name_Y". Therefore, all the templates you are using in a single case must ave a different name. 
The line is the following: `"template name": "name_of_your_template"`

"contracts" is a description of the contracts used by the agent. It requires the name of the contract, its nature and its subclass. A contract is needed for each nature and each subclass involved.
`"contract_key":  {"nature_name": "your_nature_name", "contract_subclass": "your_contract_subclass"}`

"composition" is a description of the different devices owned by the agent.
The line is the following: `"subclass": [{"name": "device_name", "data_profiles": {"user": "user_profile", "device": "technical_profile"}, "quantity": [min,max], "contract": "contract_key"}]`

The following piece of code is an example of template

    {
      "template name": "egoist_family",
    
      "composition": {
        "Background": [{"name": "Background", "data_profiles": {"user": "ECOS", "device": "ECOS_5"}, "quantity": [1,1], "contract": "LVE_BAU"}],
        "WashingMachine": [{"name": "WashingMachine", "data_profiles": {"user": "ECOS_1", "device": "ECOS"}, "quantity": [1,1], "contract": "LVE_BAU"}],
        "Dryer": [{"name": "Dryer", "data_profiles": {"user": "family", "device": "medium_consumption"}, "quantity": [1,1], "contract": "LVE_BAU"}],
    
        "Refrigerator": [{"name": "Refrigerator", "data_profiles": {"user": "refrigerator", "device": "medium_consumption"}, "quantity": [1,1], "contract": "LVE_BAU"},
          {"name": "Freezer", "data_profiles": {"user": "freezer", "device": "medium_consumption"}, "quantity": [1,1], "contract": "LVE_BAU"}],
        "Heating": [{"name": "Heating", "data_profiles": {"user": "residential", "device": "house_elec"}, "quantity": [1,1], "contract": "LVE_BAU", "parameters": {"location":  "Pau"}}],
    
        "HotWaterTank": [{"name": "HotWaterTank", "data_profiles": {"user": "ECOS_5", "device": "5_people_elec"}, "quantity": [1,1], "contract": "LVE_BAU"}],
        "Charger": [{"name": "Charger", "data_profiles": {"user": "default", "device": "laptop_charger"}, "quantity": [1,4], "contract": "LVE_BAU"}],
    
        "PV": [{"name": "PV", "data_profiles": {"device": "standard"}, "quantity": [1,1], "contract": "LVE_BAU", "parameters": {"surface": 5, "location":  "Pau"}}],
        "SolarThermalCollector": [{"name": "SolarThermalCollector", "data_profiles": {"device": "standard"}, "quantity": [1,1], "contract": "LTH_BAU", "parameters": {"surface": 1, "location":  "Pau"}}]
      }
        
      "contracts": {
        "LVE_BAU":  {"nature_name": "LVE", "contract_subclass": "EgoistContract"},
        "LTH_BAU":  {"nature_name": "LTH", "contract_subclass": "EgoistContract"}
      },
    }



