---
name: isaac-lab-training
description: Sets up, runs and debugs NVIDIA Isaac Lab reinforcement-learning tasks against the installed Isaac Sim and Isaac Lab versions - reads the task's scene, observation, action, reward and termination config, runs a short headless smoke test, diagnoses stalled training from reward scales, termination rates and NaNs, and changes one thing per tracked run. Use when a user says "train in Isaac Lab", "my Isaac Lab policy doesn't learn", "reward tuning", "Isaac Lab task config", "rsl_rl train.py", or "headless training".
---

# Isaac Lab training

Use for RL tasks in Isaac Lab on Isaac Sim. Isaac Lab's APIs and paths changed between major versions (1.x used `omni.isaac.lab` packages and `source/standalone/...` scripts; 2.x uses `isaaclab` packages and `scripts/...`), so detect the versions before naming any API.

## Step 1: versions and hardware (before anything else)

```sh
nvidia-smi                                   # GPU, driver, memory
./isaaclab.sh -p -m pip show isaacsim isaaclab   # pip installs; or read the VERSION file in the Isaac Sim install dir
cat VERSION                                   # in the Isaac Lab repo root
git -C <IsaacLab repo> describe --tags
```
Report Isaac Sim, Isaac Lab, Python, GPU and driver. Check the pair against the Isaac Lab release notes' compatibility table. Use only APIs and script paths that exist in the installed version (grep the repo: `grep -rn "class RewardsCfg" source/`); refuse to copy code written for another major version without porting it.

## Step 2: read the task config

Find the task registration (`gym.register(id="Isaac-...", ...)`) and its env config class (manager-based: a `ManagerBasedRLEnvCfg` subclass; direct: a `DirectRLEnvCfg` subclass). List:
- scene: robot asset, terrain, sensors, `num_envs`, `env_spacing`,
- observations: each term, its noise and scaling,
- actions: type (joint position, effort, velocity) and scale,
- rewards: each `RewTerm` with its function and `weight`,
- terminations: each `DoneTerm`, and `time_out`,
- `episode_length_s`, `decimation`, `sim.dt` (control period = dt x decimation),
- the agent config (rsl_rl `RslRlOnPolicyRunnerCfg`, skrl, rl_games or Stable-Baselines3): learning rate, steps per env, mini-batches, entropy.
List available tasks with `./isaaclab.sh -p scripts/environments/list_envs.py` (2.x path).

## Step 3: headless smoke test before a full run

```sh
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task <Task-Id> --headless --num_envs 64 --max_iterations 10
```
(Other frameworks: `scripts/reinforcement_learning/skrl/train.py`, `rl_games`, `sb3`. Isaac Lab 1.x: `source/standalone/workflows/rsl_rl/train.py`.) Report: it starts without errors, steps per second, GPU memory used (`nvidia-smi` during the run), and any warnings. Scale `num_envs` up only after it passes.

## Step 4: full run and monitoring

Run with a clear run name (`--run_name <change>`; rsl_rl writes to `logs/rsl_rl/<experiment>/<date>_<run_name>`). Watch TensorBoard: `./isaaclab.sh -p -m tensorboard.main --logdir logs/rsl_rl/<experiment>`.

## Step 5: when training stalls

Check from logs before touching hyperparameters:
1. **Reward scale**: per-term episode rewards (`Episode_Reward/<term>` in TensorBoard). One term dominating by 10x or more, or a penalty larger than all positive terms (the policy learns to end episodes early), is the usual cause.
2. **Terminations**: `Episode_Termination/<term>` rates. Episodes ending in the first few steps (bad reset poses, too-strict contact termination) stop learning.
3. **NaNs/infs**: in observations, actions or loss (check `Loss/value_function`, `Policy/mean_noise_std`); clip observations, check physics (inter-penetration at reset, too large `sim.dt`).
4. **Action scale**: actions too large saturate joints; too small, nothing moves.
5. **Value loss and entropy**: exploding value loss suggests reward scale; collapsing noise std early suggests too low entropy.
Then change one reward weight or one hyperparameter per run and record it.

## Step 6: evaluate

```sh
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/play.py --task <Task-Id> --num_envs 32 --checkpoint <path/model_XXXX.pt>
```
Add `--video --video_length 200` to record (needs `--enable_cameras` in some versions). Report mean episode return and length, and the task's success metric.

## Rules

- Never claim a policy works from training reward alone; evaluate with `play.py`.
- Sim-to-real deployment on a physical robot is outside this skill; state that it needs domain randomization review and staged hardware testing with the user present.

## Output

```
Isaac Sim <x>  Isaac Lab <y>  GPU <model, memory>  Framework <rsl_rl / skrl / ...>
Task: <id>  control dt: <dt x decimation>  episode: <s>

Rewards:
| Term | Function | Weight |

Smoke test: pass/fail, <steps/s>, <GPU memory>

Runs:
| Run name | Change from previous | Iterations | Mean reward | Episode length | Key term / termination rates | Notes |

Best run: <name>
Reproduce: ./isaaclab.sh -p scripts/reinforcement_learning/<fw>/train.py --task <id> --headless --num_envs <n> --seed <s> --run_name <name>
```
