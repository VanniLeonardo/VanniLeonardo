# Leonardo Vanni

**3D and 4D computer vision** · M.Sc. Mathematics in Science and Engineering, Technical University of Munich · Computer Vision Researcher, BMW Group

I build computer vision systems that reconstruct moving 3D scenes and estimate when their predictions can be trusted. My work covers 3D/4D reconstruction, egocentric vision, multiple-view geometry, Gaussian Splatting, and uncertainty estimation for 3D foundation models.

[leonardovanni.com](https://leonardovanni.com) · [Research CV](https://leonardovanni.com/cv/leonardo-vanni-research-cv.pdf) · [LinkedIn](https://www.linkedin.com/in/leonardo-vanni/) · [info@leonardovanni.com](mailto:info@leonardovanni.com)

---

## Research

**[Topology-Aware 4D Gaussian Splatting for Egocentric Videos](https://topoego.github.io)** — First author, **3DV 2027**
With Stefano Gasperini (TUM), Federico Tombari (TUM & Google), and Chiara Plizzari (Bocconi). 4DGS methods deform a fixed representation, so cutting, assembling, opening, and closing break them. Topo-4DGS gives each part its own rigid motion after the event and activates or deactivates Gaussians as surfaces appear or disappear. It ranks first in all eight event-type and dataset groups, with +4.47 dB PSNR over the strongest baseline on post-event frames. Comes with TopoEgo, the first benchmark of topological changes in egocentric video: 24 sequences from EPIC-KITCHENS and Ego4D, 34 annotated events. [Project page](https://topoego.github.io) · [arXiv](https://arxiv.org/abs/2611.16012) · [Benchmark](https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark).

**Current work (2025 – present)** — A manuscript under review on reliability estimation for 3D foundation models. Details after the review; see the [research page](https://leonardovanni.com/research/).

**[SE(3) Uncertainty for VGGT](https://leonardovanni.com/thesis/)** — B.Sc. thesis, Bocconi University, 2026
Extends VGGT with a lightweight branch that predicts full 6×6 camera-pose covariances on SE(3) while the backbone and pose predictor stay frozen. On held-out CO3D the uncertainty ranks frames by pose error, is calibrated on typical frames without rescaling (fitted temperature 1.01), and matches the structure of bundle-adjustment covariances. On dynamic EPIC-KITCHENS video it flags the whole reconstruction as unreliable. [Code & weights](https://github.com/VanniLeonardo/Bachelor-Thesis) · [Thesis (PDF)](https://github.com/VanniLeonardo/Bachelor-Thesis/releases/download/v1.0.0/bachelor_thesis.pdf).

**[Prosthetic Arm Vision](https://github.com/VanniLeonardo/Prosthetic-Arm)** — Computer Vision Lead, BAINSA & Politecnico di Milano, 2024 – 2025
Real-time pipeline combining object detection, monocular depth, segmentation, hand tracking, and Kalman-filtered 3D state to decide whether a grasp is feasible before an EEG-controlled prosthetic hand closes. GUI demonstrator, containerized deployment. [Report](https://www.researchgate.net/publication/393399982_Vision-Based_Grasp_Validation_for_Prosthetic_Arms_using_3D_Scene_Analysis).

## Open source

**[Kornia](https://github.com/kornia/kornia)** — contributor since June 2026 · [merged pull requests](https://github.com/kornia/kornia/pulls?q=is%3Apr+author%3AVanniLeonardo+is%3Amerged)

- Geometric-convention fixes across the library: pixel normalization in 2D image warps, the sampling-grid axis order in 3D warps, and SOLD2 descriptor sampling
- Five-point essential-matrix solver made robust and differentiable: fixed a regression that broke about half of all minimal samples, crashes on degenerate inputs, and missing gradients for fewer than nine correspondences
- Stereo evaluation metrics: MAE, RMSE, bad-pixel, and KITTI D1, with tests and documentation

## Focus

- **Geometry:** multiple-view geometry, SE(3) and Lie-group uncertainty, bundle adjustment, dynamic-scene reconstruction
- **Learning:** Gaussian Splatting, 3D foundation models, calibration and confidence-based abstention
- **Stack:** Python, PyTorch, CUDA, NumPy/SciPy, OpenCV, COLMAP, ROS2, Docker, Weights & Biases

## Background

- **Now:** Computer Vision Researcher (Working Student) at BMW Group, end-to-end autonomous driving — since Nov 2026.
- **M.Sc.** Mathematics in Science and Engineering, TUM — Oct 2026 – Sep 2028 (expected). Focus: robotics perception, multiple-view geometry, 3D learning.
- **B.Sc.** Mathematical and Computing Sciences for Artificial Intelligence, Bocconi University — 110/110 cum laude, GPA 29.69/30, 2026. Exchange semester at École Polytechnique (GPA 4.3/4.0).
- Previously: Computer Vision Researcher at Vision Dental (CT reconstruction, 3D U-Net segmentation, voxel-level uncertainty); ML Engineer at Accenture; Head of Research at BAINSA, mentoring 60 student researchers.
