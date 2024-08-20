## Description
The `StoneSoupEnv` class contains a function for setting up scenarios within the gym environment. This function is `_scenario_creator()`, which takes the file path of the `scenario_config.yaml` file. This file has all the data related to the scenario and the environment. With this data the scenario creator can intitalise the environment with all variables reflecting those specified in the yaml file. This allows the developer to customise the environment through the yaml file.

## Usage
The scenario creator is handled within both the constructor of the `StoneSoupEnv` (`__init__()`) an within the `reset()` function of the `StoneSoupEnv`. This is because the environment is initialsed/reset at the start of every new episode when running the environment. This means making sure that the state of the environment is consistent with each episode, i.e. making sure the dimensions remain the same for each episode, based on the dimensions specified in the `scenario_config.yaml`.

However, not everything is the same with each episode in the scenario. In order to promote a more robust agent, the `_scenario_creator()` has a `reset` parameter, which, when true, will randomise the starting direction of known targets and the sensor platform, as well as randomising the transition model used. The ensures that no two episodes are the same and the trained agents avoid over-fitting by learning consistent patterns from identical episodes.

## Best Practice

The scenario function should only be used as part of the existing gym environment code. It is a key part of the gym environment and does not serve a purpose separate from it. In order to test and use the scenario creator function, simply perform a headless run of the environment using `run_env.py`, making sure to enable rendering by adding the `-r` argument to the end of the command. This will visualise the environment, allowing the user to see what remains consistent with each episode, as well as seeing the randomness of the targets after reset. 

## Example
The following gif is a visualisation of multiple episodes being run. It starts with the initial scenario, before playing out the episode and then resetting, which can be identified by all the targets restarting in the middle of the scenario.

![render_28 06 2024_151719584733](https://github.com/user-attachments/assets/68ab9ec2-779d-44ae-848d-1bb0f2c094ca)


## Code to run
The scenario creator code is run every time the gym environment is run. One way of running the gym environment and seeing the scenario play out is by running the headless script with visualisation. THis can be done with the following command.

`python ReinforcementLearning/scripts/run_env.py -r`