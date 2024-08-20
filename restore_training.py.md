## Description
This is for continuing training from a previous sequence of training iterations. That is, when train.py has stopped running, a checkpoint will be available in the training session folder `ray-runs/`. Using these checkpoints, you can continue the training the agent from that checkpoint, saving time and recovering from training sessions that may have failed due to an error.

## Usage
This script should only be used for the purpose of continuing already existing training sessions. This means that it can not be used to start training a brand new agent, as it requires the checkpoint grandparent path as input. Once the training has been restored and continued it will behave the same as train.py, meaning you can cease training with Ctrl + C and depending on the number of iterations covered, a new checkpoint will be generated. You will also be able to analyse the metrics from the callbacks using tensorboard, like you would with train.py.

## Best Practice
`restore_training.py` is only used for the continuation of existing training runs. This means that a path to a training run folder has to be provided in order for it to function correctly. If no existing folder path is provided then the script will fail to continue training. For this reason it is recommended to make sure the latest checkpoint path is provided as the argument for this script. The primary use of this script for continuing training from the last checkpoint before training was interrupted (either through manual interruption with Ctrl + C, or through a rare training error with ends the training cycle unexpectedly.) This allows the user to continue training from a later stage, rather than having to start over from the beginning with a completely untrained agent.

## Example
Below are two instances of the same agent, one when there was only one checkpoint before training ceased, and the other after training was restored and a new checkpoint was created after a few iterations.

Before restored training:

![Screenshot from 2024-08-19 09-02-11](https://github.com/user-attachments/assets/15f23d40-0b97-45fd-8832-a85eb13167e9)

After restored training:

![Screenshot from 2024-08-19 09-02-25](https://github.com/user-attachments/assets/eb825a8d-6b61-416a-b652-21d98d9f49f8)



## Code to Run
The following command is used to continue the training run from a specific checkpoint.

`python ReinforcementLearning/scripts/restore_training.py --chkp PPO_StoneSoupEnv-v1__07.02.2024_08.48.14/PPO_StoneSoupEnv-v1_70146_00000_0_2024-07-02_08-48-14/checkpoint_000224`

In addition to the checkpoint argument, users can also specify the local directory where the runs are stored, like in the following command.

`python ReinforcementLearning/scripts/restore_training.py --chkp PPO_StoneSoupEnv-v1__07.02.2024_08.48.14/PPO_StoneSoupEnv-v1_70146_00000_0_2024-07-02_08-48-14/checkpoint_000224 --local-dir ReinforcementLearning/logs/ray_runs/`