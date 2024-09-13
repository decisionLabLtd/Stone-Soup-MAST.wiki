This short guide will allow you to get started using the MAST RL features. This will include:

* Setting up the virtual environment
* Setting up a scenario
* Running a headless script
* Training an agent
* Evaluating a trained agent
* Restoring a training session

## Setting up the local repo

In order to assure that the correct versions of all the libraries and modules are setup correctly, we have provided instructions for installing all requirements through a virtual environment. These install instructions can be found below and are also in the README.md. They assume that you already have pip, conda, and python installed.

The instructions are as follows:

Using **pip** and **conda**:
```sh
$ conda create --name myenv python=3.9
$ conda activate myenv
$ pip install -r requirements.txt
$ cd StoneSoup
$ pip install -e .
```

Note: Be sure the change your directory back to the parent directory using `cd ..` after running the above commands.


## Setting up a scenario

MAST uses .yaml files to store scenario data. This includes various details about the environment, the targets, the platforms, and the sensors. Specifically, the 'scenario_config.yaml' is currently used to store:

* The target transition models
* The initial ground truth state of each target
* The maximum sensors per platform
* Platform type
* Platform sensors
* Number of unknown targets
* Episode threshold
* Scenario dimensions (environment size)
* Velocity limit
* If actionable sensors are enabled
* The actionable properties of individual sensors

The scenario config is designed to be handled dynamically, with the option to customise various aspects of the scenario, such as the sensor types used on a specific platform, or the number of known targets in the scenario. Since the `scenario_confg.yaml` has a very strict structure and format to it, we have created a python script that can be hardcoded to generate yaml files in the correct format. This script (`yaml_generator.py`) should be used whenever any significant changes need to be made to the scenario, such as adding additional sensors or actionables. This assures that the resulting yaml file will use the correct syntax and can be read accurately. When reading through the `yaml_generator.py`, you can make any additions you desire as long as it fits in with the dictionary structure defined in the code comments and the yaml file comments. Once you have made the desired changes in the python script, you can simply run it with the following command to generate to yaml file:

`python ReinforcementLearning/scripts/yaml_generator.py`


## Running a headless script

Headless scripts are essentially instances of the gym environment run without training or using a decision function, with actor actions determined at random at each time step. These are useful for testing the gym environment and making sure that agent actions are valid and as expected. In MAST, the script we use for running headless environments is `run_env.py`.

The 'run_env.py' documentation goes into detail, covering the various arguments that can be applied to the headless script in order to get certain results. To run the headless script with default settings, you can run the following in a console/command line from the project root:

`python ReinforcementLearning/scripts/run_env.py`

This will run a sequence of episodes, outputting the positions and actions of all platforms in the environment. If the run ends without any error messages then the environment runs correctly.

## Training an agent

The main feature of MAST is the ability to train RL agents, using the Stone Soup framework as the environment. In order to process the output of each step of the environment, our observations, reward, metric information, and termination state are passed to the gymnasium environment and are used for training RL agents, generating and applying actions from the agent action space. With each iteration, the observations and rewards of each action are used for learning.

Once you have a functioning environment, you can use the the `train.py` script to start training your agent. This script will iteratively train the agent in batches of episodes, generating checkpoints every few iterations. These checkpoints both save the current state of the agent, meaning that they can continue to be trained after training is stopped, and is also stored in a folder containing the metric data history for the entre training process. This metric data can be viewed using tensorboard, and provides insight into the success of the training session. Training from the training script will continue until an error is faced or if the user cancels training with `Ctrl + C` in console. To start training an agent with default settings, use the following command in console:

`python ReinforcementLearning/scripts/train.py`

You will usually want to train an agent for several hours or days in order to produce high performing one. You can find more details on how to use the `train.py` script in corresponding wiki page of the same name.

[insert tensorboard command and example output here]

## Evaluating a trained agent

Once you have a trained agent, with a checkpoint that has the most learning experience, you will want to test it out to see how it acts within the environment. To do this, you can use the `eval.py` script, which will take the checkpoint path of the trained agent and run it in a few scenario iterations, with outputs visible to the user. This particularly useful when combined with rendering to view the agent acting in real-time, showing exactly what kind of behaviour it has. You can run the evaluation script with the following command:

`python ReinforcementLearning/scripts/eval.py <trained-agent-path>`

Where `<trained-agent-path>` is the path to the trained agent. This will run a few episodes to demonstrate the agent.


## Restoring a training session

Sometimes when training an agent, training may stop before the agent has reached a suitable state, either through an error or an early 'Ctrl+C' cancelled training session. To avoid having to train agents from the beginning each time, we can use checkpoints to save their trained state. With these saved states of training, we can use a restore script to continue training from the point the checkpoint was made, meaning that the agent can continue to improve without having to start over. To continue running an existing checkpoint, you can run the `restore_training.py` script with the following command:

`python ReinforcementLearning/scripts/restore_training.py <path-to-checkpoint>`

Where `<path-to-checkpoint>` is the path to the partially trained agent checkpoint.

