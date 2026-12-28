#  <center> 🔥 SmokeBench: A Real-World Dataset for Surveillance Image Desmoking in Early-Stage Fire Scenes [ACM MM 2025 Datasets Track]
![visitors](https://visitor-badge.laobi.icu/badge?page_id=ncfjd/SmokeBench)
[![GitHub Stars](https://img.shields.io/github/stars/ncfjd/SmokeBench?style=social)](https://github.com/ncfjd/SmokeBench)
<!-- 

> [[Paper]()]

-->

> [Wenzhuo Jin](https://github.com/B1LL011)* <sup>1</sup>, [Qianfeng Yang](https://qianfengy.github.io/)* <sup>2</sup>,Xianhao Wu* <sup>3</sup>, [Hongming Chen](https://scholar.google.com/citations?user=2DBuqfkAAAAJ&hl=zh-CN&oi=sra) <sup>4</sup>,  [Pengpeng Li](https://scholar.google.com/citations?user=Y-VG6gMAAAAJ&hl=zh-CN&oi=sra) <sup>5</sup>, [Xiang Chen](https://cschenxiang.github.io/) <sup>5</sup>
>
> Beijing Jiaotong University<sup>1</sup>, Dalian Polytechnic University<sup>2</sup>, Nanjing University of Aeronautics and Astronautics<sup>3</sup>,  Dalian Martime University<sup>4</sup>, Nanjing University of Science and Technology<sup>5</sup>

> [[Paper](https://arxiv.org/pdf/2509.12701)]

 **🔥🤖 News:** Check out our latest work [**SmokeVLA**](https://arxiv.org/abs/2612.10315), which extends visual restoration under smoke degradation from image-level restoration to embodied intelligence through behavior-aligned visual restoration for Vision-Language-Action (VLA) models.

 **👉️ Welcome to visit our website (专注底层视觉领域的信息服务平台) for low-level vision:[https://lowlevelcv.com/](https://lowlevelcv.com/)**

---

### ⛳️ To do

* ✔ Release the dataset
* ✔ Release the visual results
---

### :hammer: Dataset pipeline
![image](https://github.com/ncfjd/SmokeBench/blob/main/pipeline_diagram.png)

---

### 🔎 Illustration of the SmokeBench
![image](https://github.com/ncfjd/SmokeBench/blob/main/sample.png)

---

### ⬇️ Dataset Download
| Download Link | Description |
|---------|------|
| [Google Drive](https://drive.google.com/file/d/1NfusIRKwB9el2TpD2xYMOB1fIxPf8PW8/view?usp=drive_link) / [Baidu Netdisk]( https://pan.baidu.com/s/15mE9RGq8PgkD5WVlidSvfw) (refs)  | Tran: 9,875 pairs.    Test: 100 pairs. |

---


### 📘 Quantitative Results
![image](https://github.com/ncfjd/SmokeBench/blob/main/quantitative_results.png)

---

### 📷️ Visual Results

We provide evaluation code ([Python Code](https://github.com/ncfjd/SmokeBench/blob/main/evaluation.py)) to assess PSNR, SSIM, and LPIPS results. You need to set the parameters `--generated_images_path`, `--target_path`, and `--Score_save_path`.

> If WeatherBench is helpful for you, please help star the GitHub Repo. Thanks!
>
> 
| Method | Download Link |
|---------|------|
| FFA-Net | [Google Drive](https://drive.google.com/file/d/1rCwL0bCst3kS_PuguN_r2ZP4HuN0o4S2/view?usp=sharing) / [Baidu Netdisk]( https://pan.baidu.com/s/1O_uIBhYeVLRsiNLGqeqpyg) (6666) |
| MPRNet  | [Google Drive](https://drive.google.com/file/d/1CWhdCwojkxDOmM0Xwz7mwc56LuKcxmx_/view?usp=sharing) / [Baidu Netdisk](https://pan.baidu.com/s/1W7xnDL2Fq_Ch-zZyINglAQ) (6666) |
| Restormer | [Google Drive](https://drive.google.com/file/d/1LrFfSMMDrjP67-F8E0wfZreaRLAtxOD6/view?usp=sharing) / [Baidu Netdisk](https://pan.baidu.com/s/1sCEOHKupxVRY_y8n7yzzZA) (6666) |
| Uformer  | [Google Drive](https://drive.google.com/file/d/1l1JHRyU0K11UC8332SWFTnFXJpJ4mkcX/view?usp=sharing) / [Baidu Netdisk](https://pan.baidu.com/s/1HFGHgmM4kdyNzOJ0sD5ppw) (6666) |
| DehazeFormer | [Google Drive](https://drive.google.com/file/d/1Eyeue81gZSfbhfeqzx0UGijSHi6kOvAs/view?usp=sharing) / [Baidu Netdisk](https://pan.baidu.com/s/1-0zYYGr2wGsPHDo1oYnFPg) (6666) |
| MB-TaylorFormer | [Google Drive](https://drive.google.com/file/d/1Z-rxdkm6_zNCGOlZcQ2Og-d6rna6x35K/view?usp=sharing) / [Baidu Netdisk](https://pan.baidu.com/s/1EIwuOmGr_gDatUVqQD-3JA) (6666) |
| X-Restormer  | [Google Drive](https://drive.google.com/file/d/1DjUzB_bpBDdkZMhzfHHBv0ESHM6HFuyE/view?usp=sharing) / [Baidu Netdisk](https://pan.baidu.com/s/14nixWy_N3IP_vdv5teks0Q) (6666) |
| MambaIR  | [Google Drive](https://drive.google.com/file/d/1LDTg3-KUd1XYLh6yfcWvskmqQdBAVf8s/view?usp=sharing) / [Baidu Netdisk](https://pan.baidu.com/s/1bWt_kw0o-QimWPQWQG6Iyg) (6666) |

---

### ❣ Citation
```
@inproceedings{jin2025smokebench,
  title={Smokebench: A real-world dataset for surveillance image desmoking in early-stage fire scenes},
  author={Jin, Wenzhuo and Yang, Qianfeng and Wu, Xianhao and Chen, Hongming and Li, Pengpeng and Chen, Xiang},
  booktitle={Proceedings of the 33rd ACM International Conference on Multimedia},
  pages={12722--12728},
  year={2025}
}
```
---
### 📄 Dataset Usage

The SmokeBench dataset is publicly available for non-commercial research and educational purposes, including academic research, student projects, and non-commercial student competitions.

The dataset may be used for model training, evaluation, and benchmarking, provided that such use is non-commercial.

Redistribution of the dataset, in whole or in part, is not permitted without prior permission from the authors.

Representative images from the dataset may be used in academic publications, research reports, presentations, and demonstration videos, provided that appropriate attribution is given.

If you use SmokeBench in your research, please cite our paper.


---

### 📧 Contact
If you have any questions, please feel free to contact csqianfengyang@163.com.
