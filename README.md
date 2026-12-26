# fMRI practice

Notebooks for learning fMRI analysis by simulating data.

| Notebook | What it covers |
|---|---|
| [01_GLM_dartbrains](notebooks/01_GLM_dartbrains.ipynb) | Introduction to the GLM with a simulated voxel, by Luke Chang (DartBrains) |
| [02_parameter_recovery](notebooks/02_parameter_recovery.ipynb) | Can we recover known brain responses at a TR of 1.1 s and 1.8 s? |

The task timings and noise levels in notebook 02 are placeholders, so its results do not apply to a real study yet.

## Setup

```bash
python3.12 -m venv env
env/bin/pip install -r requirements.txt
env/bin/jupyter lab notebooks
```

## Credit and licence

Notebook 01 and the pictures in `images/glm/` come from [DartBrains](https://github.com/ljchang/dartbrains) by Luke Chang, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes are listed at the top of the notebook, which stays under the same licence.
