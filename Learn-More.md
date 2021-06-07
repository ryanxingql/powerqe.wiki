## 1. YML

All `# !!!` terms are important.

### Data-set

If you want to test all images, set `max_num=-1` and `start=0`.

### Multi-processing

- `nworker_pg` is recommended to be equal to `bs_pg`.
- In general, `real_bs_pg` should be equal to `bs_pg`.

### Multi-BP then step once

If you want to use one GPU to act as N GPUs, just edit the `real_bs_pg` to be N * `bs_pg`.

### Train

- If you want to resume training, edit `load_state/if_load` in YML to be `True`.
- If you want to enlarge the iteration number and continue training (maybe the model is not converged according to Tensorboard), just simply edit the new `niter` and resume training.

### Test

If you want to obtain enhanced images without evaluation, you can simply set `crit` in YML as `~` (None).

### Others

If you want to make some notes, edit `note` in YML.

## 2. Command

- If you want to delete all archived folders, `-del True`.
- If you want to make some notes, `-note blabla`.

## 3. Utility

Check [here](https://github.com/RyanXingQL/PythonUtils/wiki/Learn-More) for details.
