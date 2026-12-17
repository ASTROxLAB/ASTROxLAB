# Eang Sokheang (`ASTROxLAB`)

**M.Eng. Robotics & Control Researcher** · [Institute of Technology of Cambodia (ITC)](https://itc.edu.kh) *(Dynamics & Control Lab · Vision & Language Lab)*  
**Robotics & Embedded Systems Instructor** · National Polytechnic Institute of Cambodia (NPIC)  
**Lead Software Engineer, Team NPIC01** · 1st Place, 13th Cambodia National Robotic Competition · National Representative, **ABU Robocon 2026 (Hong Kong)**

---

### Research & Engineering Focus

I build **full-stack autonomous mobile robots** from bare-metal microcontroller interrupts (`1–10 kHz` STM32 / CAN FD) up to real-time optimal control, LiDAR–inertial state estimation, and edge perception (`ROS 2` / `C++17/20` / `CUDA` / `TensorRT`).

- **Real-Time Optimal Control & Planning:** Wheel-feasible `50 Hz` LTV-MPC (`0.85 ms` mean ADMM-QP solve time, exact per-wheel norm constraints $\|G_i u_k\|_2 \le v_{w,\max}$), `SE(2)` 6-state LQR with structure-preserving doubling DARE solver, S-Curve & Trapezoidal motion profiling, and `1–10 kHz` embedded inner loops.
- **State Estimation & Localization:** LiDAR–inertial odometry (`FAST-LIO2` / `Point-LIO` with Livox Mid-360 on Jetson AGX Orin), wheel–IMU extrinsic calibration, EKF, and Square-Root UKF.
- **Embedded Vision & Precision Agriculture:** Single-stage instance segmentation & soil-level stem localization (`3.14M` params, `85.0%` mIoU, `7.2 px` stem error) running at `40.6 FPS` (`25.7 W`) on Jetson Orin NX via dual-camera `C++/CUDA/TensorRT` + ROS 2.

---

### Selected Systems & Engineering Highlights

| System | Stack | Key Quantitative Results |
|---|---|---|
| **Wheel-Feasible Swerve LTV-MPC** | ROS 2 · C++17 · Eigen3 · ADMM-QP | `50 Hz` outer MPC (`0.85 ms` solve) + `1 kHz` inner loop; `1.6–10.7 mm` mean CTE at `1.5 m/s`; eliminates `81%` box-constraint wheel saturation |
| **Team NPIC01 — ABU Robocon 2026** | ROS 2 · Livox Mid-360 · Jetson AGX Orin · STM32H7 | Integrated `FAST-LIO2` / `Point-LIO`, `50 Hz` LTV-MPC (`3.5 m/s` holonomic base), dual-RealSense TensorRT YOLOv8 (`3–8 ms`), `1 kHz` STM32H7 CAN FD |
| **Crop–Weed Segmentation & Stem Localization** | PyTorch · CUDA · TensorRT · ROS 2 · Jetson Orin | `3.14M`-param single-stage network (`85.0%` mIoU, `69.9%` weed IoU, `7.2 px` stem error) vs. `>100M`-param 3-network baseline; `40.6 FPS` on Orin NX |
| **Swerve-Drive LQR & Simulation Suite** | ROS 2 · C++20 · Eigen3 · RViz2 | 6-state `SE(2)` LQR with doubling DARE solver, Catmull–Rom splines, friction-limited velocity profiles, 13 unit-test suites |
| **Full-Stack Swerve Platform (`SWERVExLAB`)** | ROS 2 · STM32 F4/F7/H7 · Teensy 4.1 · micro-ROS | End-to-end 2025 omnidirectional swerve stack: FreeRTOS CAN/FDCAN firmware, Fuzzy-PID, S-Curve, micro-ROS Ethernet/UART bridge |

---

### Manuscripts & Research Outputs

1. **S. Eang**, T. Tom, K. Say, L. Leang, S. Srang, and D. Valy, *"Instance masks and learned stem points from one lightweight network for stem-targeted spraying,"* manuscript prepared for *Computers and Electronics in Agriculture (COMPAG)*, 2026.
2. **S. Eang**, D. Valy, and S. Srang, *"Real-time crop–weed segmentation and stem localization for tractor-mounted precision spraying,"* Abstract, *International Symposium on Life Mechatronics (LMS 2026)*, Phnom Penh, Cambodia, Dec. 2026.
3. **S. Eang**, *"Mobile Robot Navigation Optimization Based on A3C Learning,"* B.Tech. Thesis (Grade A), NPIC, 2023.

---

### Honors & Awards

- **ACIAR Master's Research Scholarship** — Institute of Technology of Cambodia *(Sept. 2026 – Present)*
- **National Representative of Cambodia** — ABU Robocon 2026, Hong Kong *(Aug. 2026)*
- **First Place** — 13th Cambodia National Robotic Competition, Team NPIC01 *(July 2026)*
- **Team Mentor** — Robocon Cambodia *(3rd Place 2024 · 8th Place 2025)*

---

### Technical Stack

| Area | Tools & Platforms |
|---|---|
| **Languages** | `C++17/20` · `C` · `Python` · `MATLAB` · `Bash` · `LaTeX` |
| **Robotics & Control** | `ROS 2` · `Gazebo` · `Eigen3` · `FAST-LIO2` / `Point-LIO` · `MPC` · `LQR` · `SR-UKF` / `EKF` · `Convex Optimization` |
| **Perception & Edge AI** | `PyTorch` · `CUDA` · `TensorRT` · `YOLO` · `OpenCV` · Multi-Object Tracking |
| **Embedded & Hardware** | `STM32 (F1/F4/F7/H7)` · `FreeRTOS` · `CAN / CAN FD` · `Teensy 4.1` · `micro-ROS` · `NVIDIA Jetson (AGX/Orin NX/Nano)` · `Livox Mid-360` · `Intel RealSense` |
