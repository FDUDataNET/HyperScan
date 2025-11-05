# HyperScan

<p align="center">
<img src="img/framework.png" width="95%" height="20%">
</p>

## About
Source code of the paper: [Higher-Order Information Matters: A Representation Learning Approach for Social Bot Detection](https://mgao97.github.io/data/HyperScan_CIKM_pub.pdf)
## Requirements
```bash
pip install -r requirements.txt
```

## Usage
### Installation
#### Clone this repo:
```bash
git clone https://github.com/FDUDataNET/HyperScan.git
cd HyperScan/MGTAB
```
#### Install Packages
For pip users, please type the command `pip install -r requirements.txt`.
#### Dataset
We take the MGTAB dataset for an example. Please replace the corresponding data path for other social bot datasets.
#### Running
  `python train.py`

## Citation
If you find this repo useful and would like to cite it, citing our paper as the following will be really appropriate: <br>
```
@inproceedings{gao2025hi,
  title={Higher-Order Information Matters: A Representation Learning Approach for Social Bot Detection},
  author={Gao, Min and Duan, Qiang and Liu, Boen and Xiao, Yu and Wang, Xin and Chen, Yang},
  booktitle={Proceedings of the 34th ACM International Conference on Information and Knowledge Management (CIKM’25)},
  year={2025}
}
```