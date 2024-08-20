## Description
The run_env.py file is a "headless" script for initialising the `StoneSoupEnv` gym environment and running its functions, stepping the environment for a specified number of iterations and episodes. This script does not directly interact with RLLib and does not implement any Reinforcement Learning algorithm. All actions are randomly selected from the gym environment's action space.

## Usage
The run_env.py is primarily used for running the environment to monitor its output on a step-by-step basis, as well as, visualising the scenario using rendering code. Since this is a headless script, it is not used for training agents, nor is it for testing or monitoring existing trained agents. All actions chosen for each iteration are randomly selected. The primary purpose of this script is to monitor the outputs of the gym environment to make sure it is performing as expected. This includes monitoring the observation space to make sure tracks are accurate to the ground truth and making sure that the actions applied to platforms result in the expected behaviour. 

## Best Practice
The run_env.py script requires minimal to no alterations for its intended purpose. Most relevant parameters can be defined as arguments when running the script from the console, specifically the rendering parameter (`render`) for deciding if the environment is rendered, and the iterations parameter (`iter`) which determines how many iterations an episode lasts. The script is currently hardcoded to run 5 episodes, with no parameter to specify anything different. Changing this value will likely have minimal impact, although it should be noted that if the script is being run for testing purposes, it is worth running for multiple episodes to test the `reset()` function of the gym environment.

The script has been set up to print relevant information about the environment, which can be used to monitor the accuracy of the gym functions. This includes printing the position of the platform within the environment by printing a list of two lists containing the platform's x and y coordinates, respectively. Additionally, the action taken by the agent is printed in natural language i.e. "Random action: go left". These two printed outputs can then be used to check that the position values of the platform are being accurately updated based on the actions taken.

In addition to these printed outputs, the run_env.py is also capable of providing live renderings of the environment, in order to observe the platform, targets, detections, and tracks in real-time.


## Example
Below is an example output that is produced when running run_env.py:
`New episode starting`\
`FULL ACTION SPACE::::::: Discrete(9)`\
`FULL OBSERVATION SPACE:::::: Box([ 0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0.`\
 `-1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.`\
  `0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0.`\
 `-1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.`\
  `0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0.`\
 `-1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0. -1. -1.  0.  0.  0.  0.`\
  `0.  0.  0.], [2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2.`\
 `2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2.`\
 `2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2.`\
 `2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2. 2.`\
 `2. 2. 2. 2. 1. 1. 1. 1. 1. 1. 1. 1. 1. 1. 1.], (111,), float64)`\
`Position  [[0.81520259]`\
 `[0.56614176]]`\
`Random action: stay where you are`\
`Position  [[0.81521259]`\
 `[0.56615176]]`\
`Random action: go backwards`\
`Position  [[ 0.81521259]`\
 `[-1.43384824]]\`
`Random action: go backwards`\
`Position  [[ 0.81521259]`\
 `[-3.43384824]]`\
`Random action: stay where you are`\
`Position  [[ 0.81522259]`\
 `[-3.43383824]]`\
`Random action: go right`\
`Position  [[ 2.81522259]`\
 `[-3.43383824]]`\
`Random action: go right`\
`Position  [[ 4.81522259]`\
 `[-3.43383824]]`\
`Random action: stay where you are`


## Code to run
Below are examples of code to run in the console to run the run_env.py script, including the various arguments you can pass.

### Running default settings
This will run the run_env.py script with its default settings. Meaning that there will be no rendering of the environment and 50 iterations per episode.
`python ReinforcementLearning/scripts/run_env.py`

### Running with rendering
This will run the run_env.py script and include a render of the environment, the default 50 iterations per episode will be used.
`python ReinforcementLearning/scripts/run_env.py -r`

### Running with a specific number of iterations
This will run the run_env.py script and specifies 20 iterations per episode, it will not render the environment.
`python ReinforcementLearning/scripts/run_env.py -i 20`