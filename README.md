# Lab 7: Sensitivity Analysis and Scenario Discovery

*Instructor:* Jimmy Butler

Hello! This repository contains teaching materials on the topic of sensitivity analysis and scenario discovery for the Winter 2027 offering of *ENGG199: Decision Analysis for Wicked Climate Problems* at Dartmouth. In particular, the repository is organized as follows:

+ `lab07.ipynb`: the Jupyter notebook to work through for the lab. 
+ `lab07_solution.ipynb`: a Jupyter notebook with solutions to various problems left as exercises.
+ `homework.ipynb`: the lab's companion homework assignment.

## How to Do the Lab

This lab will adopt a *flipped classroom* approach. In advance of the lab session, please run through the content in the `lab07.ipynb` notebook and attempt the exercises (at least the ones you can do solo). As you work through the content, think of any questions or issues you have with the material, code, etc.; we will spend the lab session addressing these. The solutions notebook is there for your reference. Of course, I recommend looking there after you have given each exercise a substantial attempt.

To run the notebooks, you will need to clone the repository and install the associated `conda` environment. To clone, run the following:

```
git clone https://github.com/jbbutler/sensitivity_scenario_lab.git
```
Follow the below steps to install the `conda` environment and have it accessible within a Jupyter notebook. **NOTE:** these steps assume your machine has `conda` already installed. If using Dartmouth's Discovery cluster, you will first have to run `source /optnfs/common/miniconda3/etc/profile.d/conda.sh`.

1. From the root directory of the repository, create the environment. This may take a few minutes.
```
conda env create -f environment.yml
```
2. Activate the environment.
```
conda activate sensitivity-lab
```
3. Install the environment as a kernel to be used in Jupyter.
```
python -m ipykernel install --user --name sensitivity-lab --display-name "Python (sensitivity-lab)"
```

Now, you should be able to open the notebook file in Jupyter and select the kernel `Python (sensitivity-lab)`. You're ready to go!

## The Homework

There is a companion homework assignment to this lab material. The homework will be due on **TODO: insert HW due date**
