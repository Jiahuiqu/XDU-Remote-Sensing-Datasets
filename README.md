# XDU-Remote-Sensing-Datasets
Remote sensing datasets for change detection, target detection, and hyperspectral image fusion
## Change Detection Dataset
### 1. XDU-Liyukou dataset:
   
- **Description:** The XDU-Liyukou dataset is designed for multimodal change detection. It covers an area of Liyukou, Huyi, Xi'an, Shannxi Province. The dataset consists of a hyperspectral image (HSI) acquired on April 6, 2023, and an RGB image captured on November 18, 2022. The RGB Image was collected by the FILR DUO Pro R sensor and has a spatial size of 750 × 375 pixels. The HSI was collected by the Micro-Hyperspec sensor, has a spatial size of 250 × 125 pixels, and contains 194 spectral bands covering a spectral range of 0.4–1.0 µm. The ground-truth map contains three colors, where green pixels and the yellow pixels represent the changed and unchanged areas, respectively, and the blue pixels represent objects whose changed status is uncertain. The dataset encompasses diverse scenes, including trees, roads, soil, and buildings, showcasing the dynamic changes of various ground objects such as farmlands and land covers.
- **Download:** The source files of the dataset are available at https://github.com/Jiahuiqu/XDU-Liyukou-dataset.
- **Copyright:** The XDU-Liyukou dataset only can be used for academic purposes and need to cite the following paper, but any commercial use is prohibited. Any form of secondary development, including annotation work, is strictly prohibited for this dataset. 

```bibtex
@ARTICLE{11164958,
  author={Dong, Wenqian and Ren, Junying and Xiao, Song and Fang, Leyuan and Qu, Jiahui and Li, Yunsong},
  journal={IEEE Transactions on Image Processing}, 
  title={Cycle Translation-Based Collaborative Training for Hyperspectral-RGB Multimodal Change Detection}, 
  year={2025},
  volume={34},
  number={},
  pages={6347-6360},
  doi={10.1109/TIP.2025.3607609}}
```
- Code is available at https://github.com/Jiahuiqu/CT2Net.

## Target Detection Dataset
### 1. XDU-Chang'an Dataset:

- **Description:** The XDU-Chang'an Dataset is designed for hyperspectral target detection. It consists of two hyperspectral images (HSIs), namely Chang’an-3 and Chang’an-4, which were acquired in the Chang’an District of Xi’an, Shaanxi Province, China. The size of Chang’an-3 and Chang’ an 4 are 189 × 398 × 130 and 192 × 398 × 130, respectively. Both images were collected using a Headwall VNIR/SWIR full-band hyperspectrometer. Chang’an-3 and Chang’an-4 contain three and four annotated categories, respectively.
- **Download:** The source files of the dataset are available at https://pan.baidu.com/s/1WarH8IL0MhX1o5plag5ruQ?pwd=9zaw.
- **Copyright:** The XDU-Chang’an dataset only can be used for academic purposes and need to cite the following paper, but any commercial use is prohibited. Any form of secondary development, including annotation work, is strictly prohibited for this dataset.

```bibtex
@ARTICLE{10681124,
  author  = {Dong, Wenqian and Chen, Yonghui and Xiao, Song and Qu, Jiahui and Li, Yunsong},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  title   = {Incremental Detection of Hyperspectral Targets in Consistent Scenes With Continuous Learning},
  year    = {2024},
  volume  = {62},
  pages   = {1-13},
  doi     = {10.1109/TGRS.2024.3461868}}
```
- Code is available at https://github.com/Jiahuiqu/IDHT.

## Hyperspectral Image Fusion Dataset
### 1. XDU-XJ Dataset:

- **Description:** The XDU-XJ dataset is designed for hyperspectral image fusion. It was collected at Xijing University in Xi’ an, Shaanxi, China, which contains HSI taken by Headwall VNIR/SWIR Full band Hyperspectrometer and MSI (RGB image) taken by FLIR Duo Pro Rsensor. After processing, the size of HSI is 960 × 960 × 137 and the size of MSI is 3840 × 3840 × 3.
- **Download:** The source files of the dataset are available at https://pan.baidu.com/s/13-08Cpm9QlT1_5sw1lk1Aw?pwd=pmr2.
- **Copyright:** The XDU- XJ dataset only can be used for academic purposes and need to cite the following paper, but any commercial use is prohibited. Any form of secondary development, including annotation work, is strictly prohibited for this dataset.

```bibtex
@ARTICLE{10566044,
  author={Qu, Jiahui and Cui, Jizhou and Dong, Wenqian and Du, Qian and Wu, Xiaoyang and Xiao, Song and Li, Yunsong},
  journal={IEEE Transactions on Neural Networks and Learning Systems}, 
  title={A Principle Design of Registration-Fusion Consistency: Toward Interpretable Deep Unregistered Hyperspectral Image Fusion}, 
  year={2025},
  volume={36},
  number={5},
  pages={9648-9662},
  doi={10.1109/TNNLS.2024.3412528}}
```
- Code is available at https://github.com/Jiahuiqu/MoE-PNP.
