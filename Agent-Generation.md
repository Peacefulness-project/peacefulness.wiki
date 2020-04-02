# Agent Generation

## Introduction
As PEACEFULNESS is intended to simulate several thousands of dwellings, a method to create several dwellings in a row is available.

Each dwelling is equivalent to an [agent](https://github.com/GAP4HS3/code-one/wiki/Classes%5CAgent). For each  "basic" agent is described in a dedicated file under the JSON format. This description indicates which and how much [devices](https://github.com/GAP4HS3/code-one/wiki/Classes%5CDevice) the agent owns with their characteristics and their [contracts](https://github.com/GAP4HS3/code-one/wiki/Classes%5CContract).

## Using pre-defined templates


    world.agent_generation(165, "usr/AgentTemplates/GitHubExample/AgentGitHub_1_BAU.json", [cluster_elec, cluster_heat])


## Creating a template
Creating a template consists in redacting a JSON file like the one presented below. 

    {
      "template name": "1_people_BAU",
    
      "composition": {
        "Background": [["Background", "ECOS", "ECOS_1", [1,1], "LVE_BAU"]],
        "WashingMachine": [["WashingMachine", "ECOS_1", "ECOS", [1,1], "LVE_BAU"]],
    
        "Heating": [["Heating", "residential", "apartment_heat", [1,1], "heat_BAU"]],
        "HotWaterTank": [["HotWaterTank", "ECOS_1", "1_people_heat", [1,1], "heat_BAU"]]
      },
    
      "contracts": {
        "LVE_BAU":  ["LVE", "TOUEgoistContract", {"selling_price": 0.12, "buying_price": 0.11}],
        "heat_BAU":  ["Heat", "FlatEgoistContract", {"selling_price": 0.1, "buying_price": 0.08}]
      }    
    }

