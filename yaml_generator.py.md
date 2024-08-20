## Description
The yaml_generator.py script is responsible for creating the scenario_config.yaml file, which is responsible for defining all the details of the scenario. This includes defining all the StoneSoup classes used to generate platforms (`MovingPlatform`), sensors (`RadarRotatingBearingRange`) ground truth targets ('GroundTruthPath'), transition models (`CombinedLinearGaussianTransitionModel`), etc. It is also responsible for defining general scenario details such as the scenario dimensions (`scenario_dimensions`), the maximum velocity (`velocity_limit`), the maximum number of iterations per episode (`episode_threshold`), the number of unknown targets in the environment (`unknown_targets`), etc.

## Usage
The yaml_generator.py requires you to generate the yaml by hard coding the desired classes into a `CommentedMap()`. This means adding the desired parameter values for each class constructor as well. For example, when adding a transition model to the `CommentedMap()`, you have to initialise a Stone Soup transition model with its corresponding parameter requirements. Such as the following:

`data["transition_model"] = CombinedLinearGaussianTransitionModel(`\
            &nbsp;&nbsp;&nbsp;&nbsp;`model_list=[`\
                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<space>`ConstantVelocity(noise_diff_coeff=0.0, seed=None),`\
                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ConstantVelocity(noise_diff_coeff=0.0, seed=None),`\
            &nbsp;&nbsp;&nbsp;&nbsp;`],`\

This will save the a `CombinedLinearGaussianTransitionModel` with all its defined parameters to the .yaml configuration file.
            &nbsp;&nbsp;&nbsp;&nbsp;`seed=None,`\
        &nbsp;&nbsp;&nbsp;&nbsp;`)`

## Best Practice
While best efforts have been made to make the yaml_generator.py as dynamic as possible, there are limitations with regards to what can be changed from its default state. For example, all they keys referenced in the default yaml are needed for initialising the environment, this is because they represent information that is needed to generate a functional environment. One such key is the `unknown_targets` key, which is responsible of specifying how many unknown targets are in the environment. This value must be supplied in order for the gym to initialise an accurate number in the scenario. Without these key details specified, the code will not function as expected, and will likely fail. Most of the customisable elements of the yaml generator are in the form of variable numbers of certain elements such as the number of known or unknown targets, as well as variable types, such as the different transition models. These elements can be altered to add variety to the environment, having more or less of different targets, as well as their starting states and types.

## Example
The existing hardcoded scenario within the `yaml_generator.py` acts as a good example, as it can be used as a blueprint for customisation should the user want to make any changes to the scenario, while still preserving the required dictionary structure. This dictionary structure includes keys for all the required data to accurately generate a scenario within MAST.

## Code to run

To run the `yaml_generator.py`, which would update you scenario configuration, run the following command.

`python ReinforcementLearning/scripts/yaml_generator.py`