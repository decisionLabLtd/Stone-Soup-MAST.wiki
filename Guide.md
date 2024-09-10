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

## Running a headless script

Headless scripts are essentially instances of the gym environment run without training or using a decision function, with actor actions determined at random at each time step. These are useful for testing the gym environment and making sure that agent actions are valid and as expected. In MAST, the script we use for running headless environments is `run_env.py`.

The 'run_env.py' documentation goes into detail, covering the various arguments that can be applied to the headless script in order to get certain results. To run the headless script with default settings, you can run the following:

`python ReinforcementLearning/scripts/run_env.py`
