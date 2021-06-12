Please refer to [this repository](https://github.com/RyanXingQL/Image-Quality-Assessment-Toolbox) for details of image quality assessment.

## Notation

- NIQE: NIQE @ PIRM 18'
- NIQE-M: NIQE @ MATLAB built-in

## Environment

- Ubuntu 20.04.
- Tesla V100-SXM2-32GB @ 1 card.
- Intel (R) Xeon (R) Platinum 8163 CPUs @ 2.50 GHz.

## Data-set

DIV2K, 0801-0900.png

## Method

- Non-blind @ fidelity: AR-CNN, DCAD, DnCNN
- Non-blind @ realness: ESRGAN, [MW-GAN](https://github.com/IceClear/MW-GAN)
- Blind @ fidelity: CBDNet, RBQE

## Efficacy

|metric|PSNR|SSIM|LPIPS|FID|NIQE-M|PI|NIQE|MA|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|raw|N/A|N/A|N/A|N/A|2.828|3.174|3.106|6.647|
|QF=10|27.095|0.844|0.323|39.876|5.696|5.333|6.334|5.656|
|QF=10 @ AR-CNN|28.335|0.870|0.288|35.714|3.940|4.720|4.788|5.353|
|QF=10 @ DCAD|
|QF=10 @ DnCNN|
|QF=10 @ ESRGAN|27.410|0.849|0.174|29.264|2.830|3.342|3.304|6.522|
|QF=10 @ MW-GAN|24.905|0.779|0.229|33.499|5.324|
|QF=10 @ CBDNet|29.239|0.891|0.254|31.102|3.794|4.699|4.816|5.436|
|QF=10 @ RBQE|
|QF=20|29.588|0.907|0.207|17.881|4.366|4.416|4.746|5.847|
|QF=20 @ CBDNet|31.686|0.936|0.179|15.696|3.629|4.251|4.345|5.804|
|QF=20 @ RBQE|
|QF=20|30.911|0.930|0.154|11.381|3.740|
|QF=30 @ CBDNet|32.983|0.952|0.143|10.442|3.517|
|QF=30 @ RBQE|
|QF=40|31.791|0.941|0.125|8.728|3.338|
|QF=40 @ CBDNet|33.836|0.959|0.122|8.107|3.386|
|QF=40 @ RBQE|
|QF=50|32.489|0.949|0.103|6.771|3.021|
|QF=50 @ CBDNet|34.504|0.964|0.107|6.740|3.303|
|QF=50 @ RBQE|

## Efficiency

|method|params|FPS|
|-:|:-:|:-:|
|AR-CNN|20,099|32.2|
|DCAD|
|DnCNN|
|ESRGAN|1,451,011 @ gen, 987,617 @ dis|0.7|
|MW-GAN|59,808,707 @ gen, 4,098,051 @ dis|1.5|
|CBDNet|1,860,806|1.0|
|RBQE @ QF=10|(Dynamic)||
|RBQE @ QF=20|(Dynamic)||
|RBQE @ QF=30|(Dynamic)||
|RBQE @ QF=40|(Dynamic)||
|RBQE @ QF=50|(Dynamic)||

|RBQE exit|0|1|2|3|4|
|-:|:-:|:-:|:-:|:-:|:-:|
|params|298,898|743,594|1,409,672|2,333,996|3,553,430|

# RBQE Version One (down-sampled images)

Take a 5-level RBQE network as an example.

|metric|R11|R12|R13|R14|R15|R21|R22|R23|R24|R25|
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|PSNR|27.78|30.00|31.24|32.07|32.74|40.15|37.69|34.77|31.90|29.24|
|PSNR-non-blind|27.89|30.05|31.23|31.96|32.43|40.04|37.68|34.84|32.01|29.35|
|FPS*|28.3|28.6|28.3|30.0|24.3|50.02|23.8|27.6|23.6|24.2|

- PSNR-non-blind: images with QF=50/40/30/20/10 or QP=22/27/32/37/42 exit at exit 1/2/3/4/5 without IQA module.
- FPS*: In the official repo, the MATLAB-based IQAM is fed with Y channel input. Here for simplicity, we re-implement IQAM with Python and feed it with R channel input. Hyper-parameters such as exit thresholds have been tuned over the new input dataset. Since the re-implemented Python-based IQAM is much, much slower than the official MATLAB-based one, we record the FPS without IQAM as FPS*.

Fig: ave. delta PSNR of all JPEG-compressed images vs. exit threshold.

![dpsnr-vs-threshold-jpeg](https://user-images.githubusercontent.com/34084019/116222277-09162c80-a781-11eb-832e-1b4c5aa52b33.png)

Fig: ave. delta PSNR of all HEVC-compressed images vs. exit threshold.

![dpsnr-vs-threshold-hevc](https://user-images.githubusercontent.com/34084019/116222260-03b8e200-a781-11eb-8b42-c2aeaacf81a1.png)
