## Description
This script is for evaluating trained agents by running them through 100 episodes of a scenario. The purpose of this script is to test the performance of already trained agents.

## Usage
This script is for evaluation purposes and does not contribute to the training of new or existing RL agents. It takes the checkpoint path and a render boolean as inputs. The checkpoint path determines which trained agent you wish to evaluate, and the render boolean determines if the scenarios are rendered out to view the scenario in action. You should use this script as a mean of looking at the final product of a training run, seeing how the agent behaves in the environment and comparing it to the metric values it has produced.

## Best Practice
Outside of being free to select the input arguments of `eval.py`, there is not much that can or should be changed about the code. While you can change the number of episodes the script runs by hard coding a new value in the loop, there is very little reason to do this, as a run of 100 episodes is likely to reveal any major issues regarding the quality of the agent. Any errors that require more episodes to reveal are likely extremely rare "one in a one million" errors that occasionally stall training sessions. In this case it should not be a problem as the `eval.py` script is not for training purposes. If it is desired to change the numbers of episodes the agent runs for, then this can be changed in the code by hard-coding a new number, but once again this should not be necessary. 

## Example
The following is an example of an output from the `eval.py` script. It shows the actions taken by the trained agent.

`Actions from trained policy:  4`\
`Actions from trained policy:  4`\
`Actions from trained policy:  8`\
`Actions from trained policy:  7`\
`Actions from trained policy:  5`\
`############# NEXT EPISODE ##############`

## Code to Run
The following is a command for running the `eval.py` script with the assumption that the specified checkpoint path exists and contains all required checkpoint data for running the trained agent.

`python ReinforcementLearning/scripts/ eval.py --chkp PPO_StoneSoupEnv-v1__06.27.2024_00.30.45/PPO_StoneSoupEnv-v1_8166c9e5_0_2024-06-27_09-14-37/checkpoint_000565`

The following is the same command with the added argument for rendering the environment.

`python ReinforcementLearning/scripts/ eval.py --chkp PPO_StoneSoupEnv-v1__06.27.2024_00.30.45/PPO_StoneSoupEnv-v1_8166c9e5_0_2024-06-27_09-14-37/checkpoint_000565 -r True`

Note that, while there is a default value for the checkpoint argument, it is not typically suitable as it is a unique file path that is based on the date and time the agent was trained, meaning that it will become out of data as new agents are trained with new parameters and scenarios.
