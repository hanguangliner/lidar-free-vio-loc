# lidar-free-vio-loc
# LiDAR-Free Monocular Visual-Inertial Localization in LiDAR–Visual Maps via Constrained Fusion

**Supplementary Video — Submitted to *IEEE Sensors Journal***

**Authors:** Jiechu Han, Jiashuo Li, Yangyang Zou, and Yu Zhang*  
**Affiliation:** School of Artificial Intelligence, Changchun University of Science and Technology, Changchun 130022, China  
**Contact:** `hanjiechu499@gmail.com` · `lijiashuo231@gmail.com` · `zouyy@cust.edu.cn` · `zhangyu@cust.edu.cn` (*Corresponding author)

---

## Supplementary Video

---

## About This Paper & Video

We present a constrained filter fusion framework that builds a read-only LiDAR–visual prior map offline with FAST-LIVO2 (exporting both native LiDAR-associated landmarks and multi-view certified landmarks) and localizes online using **only a monocular camera and an IMU** in OpenVINS. A two-tier geometric qualification gate filters degenerate EPnP-RANSAC poses, while a fixed frame anchor, three-frame constant-velocity consistency check, bounded continuous-time covariance inflation, and Schmidt-constrained Kalman gain enable large post-drift and post-occlusion corrections without corrupting IMU biases.

This 2:28 supplementary video walks through the offline/online principles, system pipeline, and real-world plus simulated evaluations:

### Video Timeline

| Time | Section | Content Highlight |
| :--- | :--- | :--- |
| `00:00 – 00:04` | **Title & Overview** | Problem formulation: map offline with LiDAR–camera–IMU, localize online with monocular camera + IMU only. |
| `00:05 – 00:14` | **01 · Offline Principle** | True-color RGB LiDAR–visual mapping on Oxford Spires (OQ-01, 397.0 m), multi-view triangulation & certification ($e_j^{\mathrm{RMS}} \le 1.5\text{ px}$), and export of native ($N$) and certified ($C$) 3-D landmarks. |
| `00:15 – 00:25` | **02 · Online Principle** | LiDAR-free monocular VIO + constrained fusion on Oxford Spires (PS1): KLT + AKAZE 2-D–3-D matching, two-tier Hessian qualification ($\lambda_{\min}(H_k^n) \ge 1$), fixed-anchor innovation gating, and bounded recovery with zero gyro-bias shift. |
| `00:26 – 00:42` | **System Architecture** | Four-stage pipeline walkthrough: prior-map construction, verifiable map frontend, fixed anchor & three-frame motion consistency recovery ($\varepsilon_g \le 0.1\text{ m}$), and Schmidt-constrained atomic commit to OpenVINS MSCKF. |
| `00:43 – 01:15` | **Indoor Cross-Recording (H21)** | Live feature tracking, planar trajectory, and 3-D error comparison (`Map 02 → Query 01`). During a close-range monitor occlusion, 9 degenerate candidates are rejected before a 48-inlier recovery reduces position error from 0.526 m to 0.133 m. |
| `01:16 – 01:45` | **Outdoor Large-Scale (Oxford PS1)** | 397.03 m Observatory Quarter loop restoration: 54.3 s pre-anchor wait followed by continuous anchored fusion (81.07% coverage), achieving 0.615 m median 3-D RMSE (0.285 m XY RMSE) vs. 1.076 m for OpenVINS. |
| `01:46 – 02:20` | **Simulation & Ablations (UE4 AirSim S2)** | Exact 6-DoF ground-truth UAV corridor flight (175.6 m) with a 6-s visual blackout (`65–71 s`). Full system stays below 0.18 m error across all three replays with zero recovery delay, compared against OpenVINS, Arm A, Nominal-only, and Native-only ablations. |
| `02:21 – 02:28` | **Summary** | Position RMSE reductions across all five evaluated trajectories: H12 (−53%), H21 (−84%), PS1 (−43%), Sim S1 (−72%), and Sim S2 (−81%). |

---

## Key Experimental Results

* **Indoor Cross-Recording (vs. Offline FAST-LIVO2):** Median 3-D RMSE drops from 0.215 m to **0.102 m** on H12 (−52.6%) and from 0.926 m to **0.146 m** on H21 (−84.2%). Under a fixed initial anchor on H12, continued fusion reduces median RMSE from 0.218 m to **0.114 m** (−47.7%).
* **Outdoor Restoration (Oxford Spires PS1):** Achieves **0.615 m** median 3-D RMSE and **0.285 m** planimetric XY RMSE post-anchor, while delineating the local retrieval scope on cross-session queries (P1/P2).
* **UE4 AirSim UAV Simulation (Exact 6-DoF GT):** Reduces three-replay mean RMSE relative to map-free OpenVINS by **71.9%** on S1 (**0.156 ± 0.051 m**) and **80.7%** on S2 (**0.153 ± 0.025 m**), holding peak error below **0.18 m** throughout the 6-second visual blackout.

---

## Acknowledgements

This work was supported by the National Natural Science Foundation of China (No. 62405030) and the Natural Science Foundation of Jilin Province (No. YDZJ202401634ZYTS).

https://github.com/user-attachments/assets/6fca10e7-bcfa-41f9-97c0-5dbc3db626af



https://github.com/user-attachments/assets/6025a935-cc61-400f-a379-a3f46af3584f

