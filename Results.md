# Updating Version

Env:

- Ubuntu 20.04.
- Tesla V100-SXM2-32GB @ 1 card.
- Intel (R) Xeon (R) Platinum 8163 CPUs @ 2.50 GHz.

- ARCNN
  - params: 20,099
  - div2k
    - qf10
      - ave. fps: 32.2
      - psnr: 27.10 -> 28.34 dB

- ESRGAN
  - params
    - gen: 1,451,011
    - dis: 987,617
  - div2k
    - qf10
      - ave. fps: 0.7
      - psnr: 27.10 -> 27.41 dB
      - lpips: 0.3234 -> 0.1745

# Version One (down-sampled images)

## 0. Note 

- The unit of PSNR is dB.
- FPS is test with one Tesla V100-SXM2-16GB and Intel (R) Xeon (R) Platinum 8163 CPUs @ 2.50 GHz. FPS can vary depending on many conditions. Just FYI.
- Please refer to [this repository](https://github.com/RyanXingQL/Image-Quality-Assessment-Toolbox) for details of image quality assessment.

## 1. Baseline

### JPEG

|QF|10|20|30|40|50|
|-:|:-:|:-:|:-:|:-:|:-:|
|PSNR|25.83|28.00|29.18|29.98|30.64|

|metric|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|QF=10|0.826|0.292|62.206|5.662|4.863|6.033|6.232|

### HEVC (BPG)

|QP|22|27|32|37|42|
|-:|:-:|:-:|:-:|:-:|:-:|
|PSNR|38.62|36.31|33.53|30.80|28.35|

|metric|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|QP=42|0.890|0.204|41.886|3.697|3.986|4.308|6.257|

## 2. Non-blind image quality enhancement

|method|params|FPS|R11|R25|
|-:|:-:|:-:|:-:|:-:|
|**AR-CNN**|20,099|351.8|27.00|28.80|
|**DnCNN***|40,515|136.9|27.28|28.93|
|**DCAD**|40,451|269.4|27.26|28.93|

- R11: PSNR (dB) of enhanced JPEG QF=10 images.
- R25: PSNR (dB) of enhanced HEVC QP=42 images.
- DnCNN* is a modified version of DnCNN, which turns off the batch normalization (BN). Check [here](https://github.com/RyanXingQL/PowerQE/wiki/Why-turn-off-BN-in-DnCNN%3F).

## 3. Blind image quality enhancement

**CBDNet***

|params|FPS|R11|R12|R13|R14|R15|R21|R22|R23|R24|R25|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1,860,806|120.9|27.70|29.90|31.09|31.92|32.58|40.22|37.69|34.77|31.89|29.21|

- CBDNet* is a modified version of CBDNet, which is trained in an end-to-end manner without total variation (TV) loss on the noise estimation map. Check [here](https://github.com/RyanXingQL/PowerQE/wiki/Why-train-CBDNet-in-an-end-to-end-manner-without-TV-loss%3F).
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

## 4. Non-blind image perceptual quality enhancement

JPEG (QF=10)

|method|params|FPS|PSNR|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|**ESRGAN***|1,451,011|51.4|25.624|0.822|0.147|39.773|3.527|3.226|3.658|7.127|
|**S2G**|18,168,546|4.9|26.048|0.835|0.139|32.601|3.430|3.117|3.500|7.140|

HEVC (QP=42)

|method|PSNR|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|**ESRGAN***|27.172|0.865|0.121|32.475|3.423|3.146|3.502|7.112|
|**S2G**|27.466|0.870|0.115|29.945|3.237|3.057|3.385|7.139|

- ESRGAN* is a modified version of ESRGAN for quality enhancement task (ESRGAN is for super-resolution).

## 5. Non-blind video quality enhancement

(To-do)

|method|params|FPS|PSNR (dB, HEVC)|
|-:|:-:|:-:|:-:|
|**MFQEv2**|
|**STDF**|
