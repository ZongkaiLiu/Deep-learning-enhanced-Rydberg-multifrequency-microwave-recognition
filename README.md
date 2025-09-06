Source code and data for the paper:

> Zong-Kai Liu, Li-Hua Zhang, Bang Liu, Zheng-Yuan Zhang, Guang-Can Guo, Dong-Sheng Ding, and Bao-Sen Shi, ***Deep learning enhanced Rydberg multifrequency microwave recognition*** (arXiv: [2202.13617](https://arxiv.org/abs/2202.13617)).

[![DOI](https://zenodo.org/badge/408725021.svg)](https://zenodo.org/badge/latestdoi/408725021)

# Abstract
Recognition of multifrequency microwave (MW) electric fields is challenging because of the complex interference of multifrequency fields in practical applications. Due to the exaggerated properties of Rydberg atoms, exploration of Rydberg atom-based measurements for multifrequency MW electric fields is promising in MW radar and MW communications. However, Rydberg atoms are sensitive not only to the MW signal but also to noise from atomic collisions and the environment, meaning that solution of the governing Lindblad master equation of light-atom interactions is complicated by the inclusion of noise and high-order terms. Here, we solve these problems by combining Rydberg atoms with deep learning model, demonstrating that this model uses the sensitivity of the Rydberg atoms while also reducing the impact of noise without solving the master equation. As a proof-of-principle demonstration, the deep learning enhanced Rydberg receiver allows direct decoding of the frequency-division multiplexed (FDM) signal without application of multiple band-pass filters and other complex circuits. An FDM phase shift keying signal carrying a QR code with noise is decoded effectively and the information transmission rate is 600 kbps for four bins with accuracy of 99.32%. The new type of sensing technology for multifrequency MW fields reported here is expected to benefit Rydberg-based MW fields sensing and communication.

# Content

- [`notebook`](./notebook). Jupyer notebook and Mathematica notebooks containing code and explanations to reproduce the results of the paper.
- [`data`](./data). Contains the datasets used in the notebooks.


# Requirements

CPU: Intel core i7-9750H

RAM: 16 GB

GPU: GTX 1650 with 4 GB memory.


# Demo
When running the Jupyter notebook please note that **before running each section, the kernel should be restarted (Kernel >> Restart)**.

Then the results (including loss during training and confusion matrices, etc.) are visualized in the notebook.

The total run time of `deep_learning.ipynb` is about 7 hours.

Running `4bins_fitting.nb`, `20bins_fitting.nb`, and `200MHz_fitting.nb` takes about 2 hours.

Any questions about the codes or data are welcomed to the email lzk1997@mail.ustc.edu.cn or dds@ustc.edu.cn.

# License
This project is covered under the **Apache 2.0 License**.
