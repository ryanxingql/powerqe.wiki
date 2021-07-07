## 0. Notation

- src: source, e.g., raw images.
- dst: distorted, e.g., compressed images.
- tar: target, e.g., enhanced compressed images.

## 1. Data-set

DIV2K data-set. For some approaches, 32 GB memory is needed for test. You may choose to down-sample this data-set if you are limited in GPU memory.

## 2. YML

All `# !!!` terms are important.

### 2.1. Data-set

#### Test all images at source directory

Set `max_num=-1` and `start=0`.

### 2.2. Algorithm

#### automatically keep training

If you set `if_75: True` in `train` &#8594; `niter`, the training will last util the ratio of the best iteration index to the number of done iterations is no bigger than `0.75`.

It is valid only when all the designed iterations are finished.

#### multi-stage training

Each stage is independent of other stages. Thus, the loss functions, optimizers and schedulers should be assigned for each stage, respectively. Note that the network is the same for all stages.

```yml
train:
  niter:
    name: [stage1, stage2]
    niter: [!!float 4e+5, !!float 4e+5]
  
  loss:
    stage1:
      ...

    stage2:
      ...
```

#### multi-optimizer

You can assign different optimizers for different loss functions. For example, at the second stage of training GANs, the generator and the discriminator possess their own optimizers. We say we have two groups of losses named `dis` and `gen`.

```yml
train:
  loss:
    stage1:  # only calculate group1 is ok
      group1:

    stage2:
      group1:
        ...

      group2:
        ...
```

Note that in default, all optimizers possesses all parameters. If you want each optimizer to possess different parameters, edit your own algorithm, especially `create_optimizer` function. Check ESRGAN algorithm in this repo for a template.

#### multi-processing

- `nworker_pg` is recommended to be equal to `bs_pg`.
- In general, `real_bs_pg` should be equal to `bs_pg`.

#### multi-BP then step once

If you want to use one GPU to act as N GPUs, just edit the `real_bs_pg` to be N * `bs_pg`.

#### resume training

- If you want to resume training, edit `load_state/if_load` in YML to be `True`.
- If you want to enlarge the iteration number and continue training (maybe the model is not converged according to Tensorboard), just simply edit the new `niter` and resume training.

#### test without evaluation

If you want to obtain enhanced images without evaluation, you can simply set `crit` in YML as `~` (None).

#### others

If you want to make some notes, edit `note` in YML.

## 3. Command

### 3.1. Delete all archived folders

`-del True`

### 3.2. Make note at command

`-note blabla`

## 4. Approach

### 4.1. DnCNN

DnCNN is a modified version, which turns off the batch normalization (BN). Check [here](https://github.com/RyanXingQL/PowerQE/wiki/Why-turn-off-BN-in-DnCNN%3F) for details.

### 4.2. CBDNet

CBDNet is a modified version, which is trained in an end-to-end manner without total variation (TV) loss on the noise estimation map. Check [here](https://github.com/RyanXingQL/PowerQE/wiki/Why-train-CBDNet-in-an-end-to-end-manner-without-TV-loss%3F) for details.

### 4.3. RBQE

#### Exit mode

In network `forward` function, `idx_out` indicates the index of exit.

- `-1`: output all images from all exits. Used for training.
- `-2`: judge by IQA Module.
- `0, 1, 2, 3, 4`: assign exit.

For validation in training, we assign exit according to the QP/QF.

#### OOM

If you load a ckp to resume training, you may set `if_test_baseline` to be `False`. Otherwise, you may see OOM.

#### IQAM

In the official repo, the MATLAB-based IQAM is fed with Y channel input. Here for simplicity, we re-implement IQAM with Python and feed it with R channel input. Hyper-parameters such as exit thresholds have been tuned over the current test set. Since the re-implemented Python-based IQAM is much, much slower than the official MATLAB-based one, we record the FPS without IQAM in this repo.
