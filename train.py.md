## Description
This script is responsible for training the agents within the provided gym environment. Once this script is run, it will start training the RL agent by iteratively generating episodes for it to observe and infer from, updating the agents training algorithm as it receives different rewards for different actions in given any state. This script is responsible for producing the final product with a weighted network that has been to behave adaptively n order to achieve the best possible outcome. Training progress is saved in checkpoints which can be used to analyse metrics and continue training from that point onwards (using the restore_training.py).
 
## Usage
train.py is exclusively for generating and training new RL agents. It is not for further training existing ones, nor is it for evaluating existing ones, those uses are covered by restore_train.py and eval.py, respectively. Once running, the command line will regularly print updates regarding the model, including the iteration it is currently training on and the reward it has achieved up until that point. In order to produce a suitable model, it will likely need to run for several hours to refine the learning of the agent. After enough time has passed a well performing agent should be available. The training continues until the user enter Ctrl + C into console. At which point the model will stop training and the latest checkpoint will represent the final agent parameters.

## Best practice
This script should be used whenever you want to start training a **new** agent. This script is not suitable for training already existing agents. That is the purpose for `restore_training.py`. When running `train.py`, there are several arguments that can be provided to customise the training parameters. It is not necessary to fill these arguments in as they have default values available, however, you may wish to change the values from the default if you have unique training requirements. This includes specifying:
* A new path for the configuration files
* The directory where RLLib logs training data
* The number of RLLib rollout workers
* Whether to use tune settings
* The logging level used by ray
* Additional information to add to the file name

## Example
When training an agent with `train.py`, the training cycle continues until you cancel it with Ctrl+C, or when an error such as a memory error occurs. Throughout training, you can see how many iterations the agent has gone through with tables that are displayed in the console as it runs. See an example here.

![Screenshot from 2024-08-20 15-44-07](https://github.com/user-attachments/assets/eb718078-1858-46ba-b805-4d3cb97768b0)



The following is an example of a rendered output of a trained agent. You can see how the agent actively follows the closest clusters of targets, as it was trained to do with its reward function.

![render_22 07 2024_101721638873](https://github.com/user-attachments/assets/bc7f1119-e861-4de5-808d-c5a1385cb340)


## Code to Run
Several combinations of arguments can be added to the `train.py`, below is a list of commands that can be run to show the various ways you can run the code with different arguments.

If you wish to run the training script with default settings then the following is suitable:

`python ReinforcementLearning/scripts/train.py`

You can assign a custom config path using the following:

`python ReinforcementLearning/scripts/train.py --config-path "ReinforcementLearning/configs/"`

To specify the number of RLLib rollout workers, you can type the following to add 8 workers:

`python ReinforcementLearning/scripts/train.py --workers 8`

To enable tune settings, use this argument:

`python ReinforcementLearning/scripts/train.py --use-tune True`

You can choose a logging level using the following command, in this example, debugging is the selected level:

`python ReinforcementLearning/scripts/train.py --logging-level "DEBUG"`

To add additional characters to the end of your run name, use this argument:

`python ReinforcementLearning/scripts/train.py --add-to-name "-unique-name-addition`

