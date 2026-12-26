# fMRI practice

Notebooks for learning fMRI analysis by simulating data.

| Notebook | What it covers |
|---|---|
| [01_GLM_dartbrains](notebooks/01_GLM_dartbrains.ipynb) | Introduction to the GLM with a simulated voxel, by Luke Chang (DartBrains) |
| [02_parameter_recovery](notebooks/02_parameter_recovery.ipynb) | Would Trach et al. (2026) still have found cerebellar reward signals with a TR of 1.8 s instead of 1.0 s? |

Notebook 02 uses the real event timings from [Trach et al.](https://github.com/jetrach/CBPE_RL_public). It downloads them into `data/`, which is not uploaded here because their repository has no licence. It does not use our own task yet.

## Setup

```bash
python3.12 -m venv env
env/bin/pip install -r requirements.txt
env/bin/jupyter lab notebooks
```

## Credit and licence

Notebook 01 and the pictures in `images/glm/` come from [DartBrains](https://github.com/ljchang/dartbrains) by Luke Chang, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes are listed at the top of the notebook, which stays under the same licence.
