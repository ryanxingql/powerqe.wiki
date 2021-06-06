## YML

- All `# !!!` terms are important.
- `nworker_pg` is recommended to be equal to `bs_pg`.
- In general, `real_bs_pg` should be equal to `bs_pg`. If you want to use one GPU to act as N GPUs, just edit the `real_bs_pg` to be N * `bs_pg`.
- If you want to make some notes, edit `note` in YML.
- If you want to test all images, set `max_num=-1` and `start=0`.
- If you want to obtain enhanced images without evaluation, you can simply set `crit` in YML as `~` (None).

## Command

- If you want to delete all archived folders, `-del True`.
- If you want to make some notes, `-note blabla`.