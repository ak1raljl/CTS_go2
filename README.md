<div align="center">
    <h1 align="center">CTS GO2</h1>
</div>
<div align="center">
This repository provides cts implementation for go2 edu
</div>
<div align="center">
</div>
<!-- | <div align="center"> Isaac Gym </div> | <div align="center"> Mujoco </div> |
|--- | --- |
| ![isaacgym eval](isaacgym.png)  | ![mujoco eval](mujoco.png) 
</div> -->


**reference code:** [concurrentTS](https://clearlab-sustech.github.io/concurrentTS/) , [go2_rl_gym](https://github.com/wty-yy/go2_rl_gym.git)

**reference paper:**  [CTS: Concurrent Teacher-Student Reinforcement Learning for Legged Locomotion](https://arxiv.org/pdf/2405.10830) ， [Toward Reliable Sim-to-Real Predictability for MoE-based Robust Quadrupedal Locomotion](https://arxiv.org/pdf/2602.00678)

### Installation ###
1. Create a new python virtual env with python 3.8
```bash
conda create -n go2_cts python=3.8
```
2. activate conda env
```bash
conda activate go2_cts
```
3. Install pytorch:
```bash
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu126
```
4. Install Isaac Gym
- Download and install Isaac Gym from https://developer.nvidia.com/isaac-gym
```bash
cd isaacgym/python && pip install -e .
```
- Try running an example `cd examples && python 1080_balls_of_solitude.py`
- For troubleshooting check docs `isaacgym/docs/index.html`

4. clone this repository
```bash
git clone https://github.com/ak1raljl/CTS_go2.git
cd rsl_rl && pip install -e .
cd ../legged_gym
cd legged_gym && pip install -e .
```
5. dependency
```bash
pip install tensorboard pybullet==3.2.7 lxml==6.0.2 transformations==2022.9.26 onnx pyyaml imageio mujoco
```

### Train ###

```bash
python legged_gym/legged_gym/scripts/train.py --task=go2_cts
```

-  To run on CPU add following arguments: `--sim_device=cpu`, `--rl_device=cpu` (sim on CPU and rl on GPU is possible).
-  To run headless (no rendering) add `--headless`.
- **Important**: To improve performance, once the training starts press `v` to stop the rendering. You can then enable it later to check the progress.
- The trained policy is saved in `legged_gym/logs/<experiment_name>/<date_time>_<run_name>/model_<iteration>.pt`. Where `<experiment_name>` and `<run_name>` are defined in the train config.
-  The following command line arguments override the values set in the config files:
    - --task TASK: Task name.
    - --resume:   Resume training from a checkpoint
    - --experiment_name EXPERIMENT_NAME: Name of the experiment to run or load.
    - --run_name RUN_NAME:  Name of the run.
    - --load_run LOAD_RUN:   Name of the run to load when resume=True. If -1: will load the last run.
    - --checkpoint CHECKPOINT:  Saved model checkpoint number. If -1: will load the last checkpoint.
    - --num_envs NUM_ENVS:  Number of environments to create.
    - --seed SEED:  Random seed.
    - --max_iterations MAX_ITERATIONS:  Maximum number of training iterations.


### Play ###
```bash
python legged_gym/legged_gym/scripts/play.py --task=go2_cts
```

### Sim2Sim ###

This repository provides Isaac Gym policy replay in MuJoCo through `deploy_mujoco/deploy_go2.py`.

1. Make sure the TorchScript policy exists. The easiest way is to run `play.py` once after training, which will export:

```bash
legged_gym/logs/go2_cts/exported/policies/policy_1.pt
```

2. Run MuJoCo Sim2Sim:

```bash
python deploy_mujoco/deploy_go2.py
```

- Keyboard control:
  - `W / S`: forward / backward
  - `A / D`: left / right
  - `Q / E`: yaw left / yaw right

- Save video:

```bash
python deploy_mujoco/deploy_go2.py --save-video
```

### Sim2Real ###
refer to my sim2real repository [go2_sim2sim_deploy](https://github.com/ak1raljl/go2_sim2sim_deploy)
