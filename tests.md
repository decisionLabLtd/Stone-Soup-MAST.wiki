## Description
The tests stored in the tests folder are responsible for performing unit tests on the code to make sure they operate as expected. This includes testing the yaml_generator.py, the run_env.py, and the gym.py.

### test_gen_yaml.py
This test script can be run with pytest to test the output of the `yaml_generator.py` script. This includes performing existence checks to make sure all keys have data associated with them. Once it is confirmed that the dictionary contains data, the type of the data is checked to make sure no type errors occur. After this is done, length checks are performed on lists and range checks are performed on numerical values, making sure they fit within expected ranges.

### test_gym.py
This test script is run with pytest, and tests the individual values produced by its various functions, as well as the main step function. This consists mostly of testing the calculations for the step function output (observation space, processed observations, action space, rewards, termination value, and info dictionary.

### test_run_env.py
This is a relatively simple test that checks the input of the run function and checks to see if the code runs successfully without raising any errors.

## Usage
These tests can be used in two ways, they can be used as standard pytests for local testing, making sure that functions produce expected types, values, ranges, and lengths. This is useful for testing the code while developing it. This enables developers to catch unexpected behaviours that they may have otherwise missed.

In addition to this typical usage, these tests also function as checks when making PR requests on Git Hub. This acts as a safety net that prevents users from merging faulty code into the main branch. These tests can also be paired with checks performed with the Flake8 in order to have consistent code, avoiding merging code that has yet to be pre-committed.

## Best practice
It would be most beneficial to include these tests as part of Git Hub PR checks. However, it would also be beneficial to consistently run these tests locally, to avoid errors before pushing.

Note that as changes will be made to the code, for example, to the structure of the scenario config, there will likely be changes and updates that need to be made to some of these tests to accommodate the code changes.

## Example
When running the tests with pytest, the output will show how many of the tests failed. Here is an example of a pytest run that was fully successful.

![Screenshot from 2024-08-21 09-12-09](https://github.com/user-attachments/assets/2ba71e89-b6b7-4009-a459-51722ffafc62)

When the tests are integrated as part of the PR checks in Git Hub, a successful output will look similar to the following.

![Screenshot from 2024-08-21 09-28-57](https://github.com/user-attachments/assets/aa42860f-93b0-4e1c-a0f1-559b434b6742)


## Code to run

To run the code locally, you need to use pytest commands on the test scripts. This is so pytest can perform tests with each function within the script. There are three test scripts and the commands to run them are as follows.

* `pytest ReinforcementLearning/tests/test_gym.py`
* `pytest ReinforcementLearning/tests/test_gen_yaml.py`
* `pytest ReinforcementLearning/tests/test_run_env.py`