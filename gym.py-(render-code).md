## Description
The render code (mostly found in `_set_data()`, `init()`, and `step()`) handles all the the calculations relating to visualising the scenario environment as a gif, with each frame representing a step within the environment. This is done through using both the ground truth data and sensor data. In addition to visualising the episodes in real time, the renders are also saved as gifs which are stored in a render folder and can be viewed after the run.

## Usage
The primary use of the render code is for visualising the agent in order to see the learned behaviour (or random actions in the case of the headless `run_env.py`) in action. This can prove useful in spotting odd or unexpected techniques implemented by the agent. It can also help in identifying how an agent fails to perform well in a certain scenarios. The saved gifs can also be used for demonstrative purposes both in reports and presentations, helping to provide visualisations to both technical and non-technical people.

## Best practice
While the rendering is a useful feature in certain circumstances, there are situations where the render argument should be set to false and the visualisations should be avoided. Specifically, in situations where fast processing is required. The render code takes a lot of processing time in comparison to standalone training or headless script runs. It is for this reason that rendering should never be used when training agents as it will likely increase the time required for a suitable agent to be trained by over 10 times the original speed that does not use rendering.

## Example
The following gif is an example of what the output visualisation looks like when rendering is enabled.

![render_28 06 2024_151719584733](https://github.com/user-attachments/assets/b283a7e2-5dea-43f7-9395-caf79fbb5b05)


## Code to run
There are numerous scripts with rendering arguments, that enable the visualisation code. This includes the headless script which runs with a random action agent. See an example of the command to render the output here.
`python ReinforcementLearning/scripts/run_env.py -r`

The `-r` argument lets the gym environment know it has to render the scenario.
