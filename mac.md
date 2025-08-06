python3.11 -m venv .venv_again

source myoassist-venv/bin/activate

pip install -e .


## run this twice

mjpython rl_train/run_simulation.py


```
(.venv_again) (base) hariharansureshkumar@Hariharans-MacBook-Air myoassist-hari % mjpython rl_train/run_simulation.py

Traceback (most recent call last):
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/rl_train/run_simulation.py", line 1, in <module>
    from rl_train.train.train_configs.config import TrainSessionConfigBase
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/rl_train/__init__.py", line 1, in <module>
    import rl_train.envs
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/rl_train/envs/__init__.py", line 1, in <module>
    from myosuite.utils import gym; register=gym.register
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/myosuite/__init__.py", line 29, in <module>
    import myosuite.envs.myo.myobase # noqa
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/myosuite/envs/myo/myobase/__init__.py", line 7, in <module>
    from myosuite.envs.env_variants import register_env_variant
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/myosuite/envs/env_variants.py", line 11, in <module>
    from flatten_dict import flatten, unflatten
ModuleNotFoundError: No module named 'flatten_dict'
```


pip install tensorboard

```
(.venv_again) (base) hariharansureshkumar@Hariharans-MacBook-Air myoassist-hari % mjpython rl_train/run_train.py --config_file_path rl_train/train_configs/imitation_tutorial_22_separated_net_partial_obs.json --config.total_timesteps 12 --config.env_params.num_envs 1 --config.ppo_params.n_steps 4 --config.ppo_params.batch_size 4 --config.logger_params.logging_frequency 1 --config.logger_params.evaluate_frequency 1 --flag_rendering

MyoSuite:> Registering Myo Envs
Traceback (most recent call last):
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/rl_train/run_train.py", line 8, in <module>
    from rl_train.envs.environment_handler import EnvironmentHandler
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/rl_train/envs/environment_handler.py", line 3, in <module>
    from stable_baselines3.common.vec_env import SubprocVecEnv
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/.venv_again/lib/python3.11/site-packages/stable_baselines3/__init__.py", line 3, in <module>
    from stable_baselines3.a2c import A2C
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/.venv_again/lib/python3.11/site-packages/stable_baselines3/a2c/__init__.py", line 1, in <module>
    from stable_baselines3.a2c.a2c import A2C
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/.venv_again/lib/python3.11/site-packages/stable_baselines3/a2c/a2c.py", line 7, in <module>
    from stable_baselines3.common.buffers import RolloutBuffer
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/.venv_again/lib/python3.11/site-packages/stable_baselines3/common/buffers.py", line 17, in <module>
    from stable_baselines3.common.utils import get_device
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/.venv_again/lib/python3.11/site-packages/stable_baselines3/common/utils.py", line 22, in <module>
    from torch.utils.tensorboard import SummaryWriter
  File "/opt/homebrew/lib/python3.11/site-packages/torch/utils/tensorboard/__init__.py", line 12, in <module>
    from .writer import FileWriter, SummaryWriter  # noqa: F401
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/lib/python3.11/site-packages/torch/utils/tensorboard/writer.py", line 19, in <module>
    from ._embedding import get_embedding_info, make_mat, make_sprite, make_tsv, write_pbtxt
  File "/opt/homebrew/lib/python3.11/site-packages/torch/utils/tensorboard/_embedding.py", line 10, in <module>
    _HAS_GFILE_JOIN = hasattr(tf.io.gfile, "join")
                              ^^^^^
  File "/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/.venv_again/lib/python3.11/site-packages/tensorboard/lazy.py", line 65, in __getattr__
    return getattr(load_once(self), attr_name)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: module 'tensorflow' has no attribute 'io'
```


-update json path (add /train/)
```
mjpython rl_train/run_train.py --config_file_path rl_train/train/train_configs/imitation_tutorial_22_separated_net_partial_obs.json --config.total_timesteps 12 --config.env_params.num_envs 1 --config.ppo_params.n_steps 4 --config.ppo_params.batch_size 4 --config.logger_params.logging_frequency 1 --config.logger_params.evaluate_frequency 1 --flag_rendering
```


/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/.venv_again/lib/python3.11/site-packages/skvideo/io/abstract.py:514: DeprecationWarning: tostring() is deprecated. Use tobytes() instead.
  self._proc.stdin.write(vid.tostring())

run_policy_eval.py
```bash
import platform

# Set matplotlib backend to non-interactive for macOS compatibility
if platform.system() == "Darwin":  # macOS
    import matplotlib
    matplotlib.use('Agg')

```


brew install python-tk@3.11




(.venv_again) (base) hariharansureshkumar@Hariharans-MacBook-Air myoassist-hari % python ctrl_optim/run_optim.py debug
/c: cmd: command not found
Error executing configuration: Command '['cmd', '/c', '/Users/hariharansureshkumar/myoassist-hari/myoassist-hari/ctrl_optim/optim/training_configs/debug.bat']' returned non-zero exit status 127.