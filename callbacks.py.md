## Description
callbacks.py contains the CustomCallback class. This class is responsible for handling generating callbacks, including those for custom metrics generated in gym.py. These metrics are generated at each episode step and an average is then calculated at the end of each episode. These metrics can be used to analyse the change in performance of an agent during training. These metrics can be used to determine if an agent is underperforming in certain areas, which can help to identify flaws.

## Usage
The callbacks script is automatically used by RLLib to log metrics throughout training. This means that there is relatively little that can be done to use it outside of training. However, once the training is complete and checkpoints have been generated, the ray-runs/ folder can be referenced with trensorboard in order to see how all the metrics changed throughout training. This has the benefit of showing how the agent progressed and improved by monitoring both default metrics such as losss functions, as well as metric defined in the gym environment info dictionary i.e. OSPA metrics. Tensorboard makes this easy to visualise in a series of graphs.


## Best Practice
There are very few cases in which any change would need to be made for `callbacks.py`. The code is set up to automatically generate metric data during training and there is no need to edit that code if the current metric implemented are sufficient for training analysis. However, there is one condition in which changes to the `callbacks.py` script are suitable. That being when new metrics have been hard coded into the info dictionary in `gym.py`. In this circumstance, the key of the new metric should be added to `callbacks.py` in the same areas as the reset of the metrics keys used. This will generate new metric graphs that can be viewed within the training session using Tensorboard.

## Example
Since the callbacks.py is automatically run, you do not need an explicitly run it with any commands. However, once the callbacks have been run and processed by RLLib, you will want to visualise the results in order to get a better understanding of the agent through the metrics referenced in the callbacks. You can do this by running a tensorboard command with the path to the run folder of the training run you want to review. Here is an example: 
`tensorboard --logdir='/home/dylan/Documents/Work/RL/MAST/Git Repos/test/dstl-mast/ReinforcementLearning/logs/ray_runs/PPO_StoneSoupEnv-v1__07.25.2024_16.32.06/PPO_StoneSoupEnv-v1_308278d1_0_2024-07-25_17-06-20'`

This will provide a link to a tensorboard visualisation that you can view in your browser. Here are some screenshots of some examples of metrics being tracked.

OSPA metrics (min, mean, max):
![Screenshot from 2024-08-15 09-51-42](https://github.com/user-attachments/assets/03e67cb7-b082-44d7-a334-fa62c62b1ad7)

Cumulative distance of targets from platform (mean):
![Screenshot from 2024-08-15 09-54-10](https://github.com/user-attachments/assets/a3d4acd2-0581-4bcd-9d6d-58626243a5fc)

VF Loss:
![Screenshot from 2024-08-15 09-57-24](https://github.com/user-attachments/assets/30537e82-5e74-4bcb-b69e-a89c2b0bcddd)


## Code to Run
Since callbacks are handled by RLLib, all code is run automatically during training. This means there are no commands that need to be written by the user. However, using tensorboard requires the command used in the above example, paired with the path of the relevant training run as an argument. This will provide several pages of metric graphs that can used to analyse the agents performance as it is trained.