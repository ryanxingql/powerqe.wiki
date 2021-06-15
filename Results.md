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
|QF=10 @ DnCNN|28.731|0.880|0.269|34.620|3.761|4.653|4.773|5.464|
|QF=10 @ ESRGAN|27.410|0.849|0.174|29.264|2.830|3.342|3.304|6.522|
|QF=10 @ MW-GAN|24.905|0.779|0.229|33.499|5.324|4.471|5.519|6.462|
|QF=10 @ CBDNet|29.239|0.891|0.254|31.102|3.794|4.699|4.816|5.436|
|QF=10 @ RBQE|29.273|0.894|0.254|30.313|3.828|4.717|4.803|5.392|
|QF=20|29.588|0.907|0.207|17.881|4.366|4.416|4.746|5.847|
|QF=20 @ CBDNet|31.686|0.936|0.179|15.696|3.629|4.251|4.345|5.804|
|QF=20 @ RBQE|31.713|0.937|0.178|15.127|3.685|4.253|4.363|5.809|
|QF=30|30.911|0.930|0.154|11.381|3.740|4.018|4.126|6.005|
|QF=30 @ CBDNet|32.983|0.952|0.143|10.442|3.517|4.026|4.132|6.009|
|QF=30 @ RBQE|33.026|0.952|0.142|9.973|3.540|4.007|4.122|6.023|
|QF=40|31.791|0.941|0.125|8.728|3.338|3.760|3.730|6.119|
|QF=40 @ CBDNet|33.836|0.959|0.122|8.107|3.386|3.910|4.021|6.120|
|QF=40 @ RBQE|33.889|0.960|0.119|8.034|3.386|3.744|3.798|6.222|
|QF=50|32.489|0.949|0.103|6.771|3.021|3.569|3.445|6.218|
|QF=50 @ CBDNet|34.504|0.964|0.107|6.740|3.303|3.867|3.990|6.206|
|QF=50 @ RBQE|34.557|0.965|0.104|6.543|3.292|3.834|3.909|6.153|

## Efficiency

|method|params|FPS|
|-:|:-:|:-:|
|AR-CNN|20,099|32.2|
|DCAD|
|DnCNN|40,451|3.4|
|ESRGAN|1,451,011 @ gen, 987,617 @ dis|0.7|
|MW-GAN|59,808,707 @ gen, 4,098,051 @ dis|1.5|
|CBDNet|1,860,806|1.0|
|RBQE @ QF=10|(Dynamic)|9.2|
|RBQE @ QF=20|(Dynamic)|9.3|
|RBQE @ QF=30|(Dynamic)|10.0|
|RBQE @ QF=40|(Dynamic)|8.8|
|RBQE @ QF=50|(Dynamic)|7.7|

|RBQE exit|0|1|2|3|4|
|-:|:-:|:-:|:-:|:-:|:-:|
|params|298,898|743,594|1,409,672|2,333,996|3,553,430|
