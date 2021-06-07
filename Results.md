# Updating Version

Please refer to [this repository](https://github.com/RyanXingQL/Image-Quality-Assessment-Toolbox) for details of image quality assessment.

Enviroment:

- Ubuntu 20.04.
- Tesla V100-SXM2-32GB @ 1 card.
- Intel (R) Xeon (R) Platinum 8163 CPUs @ 2.50 GHz.

Data-set: DIV2K, 0801-0900.png

Notation:

- NIQE: NIQE @ PIRM 18'
- NIQE-M: NIQE @ MATLAB built-in

## 0. Baseline

### Raw

|metric|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|
|value|2.828|

### JPEG

|metric|PSNR|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|QF=10|27.095|0.844|0.323|39.876|5.696|

|QF|10|20|30|40|50|
|-:|:-:|:-:|:-:|:-:|:-:|
|PSNR|27.095|

### HEVC

pass

## 1. Image QE @ Non-blind

### QF=10

|method|params|FPS|PSNR|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|ARCNN|20,099|32.2|28.335|0.870|0.288|35.714|3.940|

### QP=42

pass

## 2. Image QE @ perceptual @ Non-blind

### QF=10

|method|params|FPS|PSNR|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|ESRGAN|1,451,011(gen)+987,617(dis)|0.7|27.41||0.1745|

### QP=42

pass

# Version One (down-sampled images)

## Blind image quality enhancement

**CBDNet***

|params|FPS|R11|R12|R13|R14|R15|R21|R22|R23|R24|R25|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1,860,806|120.9|27.70|29.90|31.09|31.92|32.58|40.22|37.69|34.77|31.89|29.21|

- R11-15: PSNR (dB) of enhanced JPEG QF=10/20/30/40/50 images.
- R21-25: PSNR (dB) of enhanced HEVC QP=22/27/32/37/42 images.

**RBQE**

Take a 5-level RBQE network as an example.

|metric|R11|R12|R13|R14|R15|R21|R22|R23|R24|R25|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|PSNR|27.78|30.00|31.24|32.07|32.74|40.15|37.69|34.77|31.90|29.24|
|PSNR-non-blind|27.89|30.05|31.23|31.96|32.43|40.04|37.68|34.84|32.01|29.35|
|FPS*|28.3|28.6|28.3|30.0|24.3|50.02|23.8|27.6|23.6|24.2|

|exit|4|3|2|1|0|
|-:|:-:|:-:|:-:|:-:|:-:|
|params|3,553,430|2,333,996|1,409,672|743,594|298,898|

- PSNR-non-blind: images with QF=50/40/30/20/10 or QP=22/27/32/37/42 exit at exit 1/2/3/4/5 without IQA module.
- FPS*: In the official repo, the MATLAB-based IQAM is fed with Y channel input. Here for simplicity, we re-implement IQAM with Python and feed it with R channel input. Hyper-parameters such as exit thresholds have been tuned over the new input dataset. Since the re-implemented Python-based IQAM is much, much slower than the official MATLAB-based one, we record the FPS without IQAM as FPS*.

<details>
<summary><b>Trade-off</b></summary>
<p>

Fig: ave. delta PSNR of all JPEG-compressed images vs. exit threshold.

![dpsnr-vs-threshold-jpeg](https://user-images.githubusercontent.com/34084019/116222277-09162c80-a781-11eb-832e-1b4c5aa52b33.png)

Fig: ave. delta PSNR of all HEVC-compressed images vs. exit threshold.

![dpsnr-vs-threshold-hevc](https://user-images.githubusercontent.com/34084019/116222260-03b8e200-a781-11eb-8b42-c2aeaacf81a1.png)

</p>
</details>
