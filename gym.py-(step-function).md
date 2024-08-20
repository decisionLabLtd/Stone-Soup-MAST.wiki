## Description

The step function is responsible for processing every action step the agent takes, and returns the agents observations (`obs`), the gained reward (`reward`), a boolean value determining if the episode has ended (`terminated`), a boolean value determining if the environment has truncated (`truncated`), and an information dictionary containing all the calculated metrics for that particular timestep (`info`). These are all calculate based on the action argument provided, which influences how the agent behaves in the current timestep.

## Usage
The step function is a key part of the gym environment. It makes use of almost all functions associated with the 'StoneSoupEnv' class and it is called millions of times during a typical training session. Without it, the environment would not be able to change or be perceived, nor would any feedback be provided to the agent. Since, the step function is part of the environment, it is used any time the environment is run, apart from initialisation and reset.  

## Best Practice
Using the step function is a standard part of the training process and it is automatically called from both `run_env.py` and `train.py`, both of which can be used to test the step function. It is highly recommended that no major changes be made to the step function, particularly any changes to scenario variables, as this can impact the behaviour of the agent as it influences its observation output. In its current state, for the default scenario, the step function works as expected.

## Example
One of the best examples to show how the step function influences the environment is by running the `run_env.py` script. In the console window, you will see a sequence of position values and subsequent actions taken by the agent. With these you can see how the agent starts in one position, generates an action, and then uses the step function to step the environment with the chosen action as input. You can see how the action influenced the position value, indicating the step function is working and using StoneSoup's transition models. See a sample of the console output here.

![Screenshot from 2024-08-20 17-21-41](https://github.com/user-attachments/assets/9ee35d76-2b1a-45db-b3dc-e45bc7f52223)

In addition to the console output, you can also view the visualisations which will show each step of the scenario played out in a visual format.

![render_22 07 2024_101721638873](https://github.com/user-attachments/assets/84c72f47-a99d-406e-ad0f-9cc52142f68f)



## Code to run

While the step function can not be run on its own, it is utilised in any script that steps through the environment. This includes the `run_env.py` which can be run with visualisations with the following command.

`python ReinforcementLearning/scripts/run_env.py -r`

You can also run the step function through numerous other scripts, namely `train.py`, `eval.py`, and `restore_train.py`. The commands to run these scripts can be found in their respective wiki pages.