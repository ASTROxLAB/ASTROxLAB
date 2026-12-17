<div align="center">

<img src="assets/banner_v2.jpg" alt="Eang Sokheang — ASTROxLAB Real 4-WIS Swerve Hardware & Robotics Research" width="100%" />

</div>

---

### Research & Engineering Focus

I build **full-stack autonomous mobile robots** from bare-metal microcontroller interrupts (`1–10 kHz` STM32 / CAN FD) up to real-time optimal control, LiDAR–inertial state estimation, and edge perception (`ROS 2` · `C++17/20` · `CUDA` · `TensorRT`).

#### Current — Institute of Technology of Cambodia (ITC) *(Oct. 2026 – Present)*
**M.Eng. (M-MIC) Student & Researcher · DC-Lab *(Dynamics & Control)* & ViLa Lab *(Vision & Language)***

- **Embedded Vision & Precision Agriculture:** Developing real-time crop–weed instance segmentation and soil-level stem localization for an electric autonomous tractor — single-stage `3.14M`-parameter network (`85.0%` mIoU, `69.9%` weed IoU, `7.2 px` stem error) deployed on NVIDIA Jetson Orin NX at `40.6 FPS` (`25.7 W`) via dual-camera `C++/CUDA/TensorRT` + ROS 2.
- **Wheel-Feasible Optimal Control:** Formulating `50 Hz` LTV-MPC in C++ (`0.85 ms` mean ADMM-QP solve time, `1.6–10.7 mm` mean CTE at `1.5 m/s`) with exact per-wheel norm constraints $`\|G_i u_k\|_2 \le v_{w,\max}`$, paired with `SE(2)` 6-state LQR (structure-preserving doubling DARE solver) and `1–10 kHz` embedded inner loops.

#### Previous & Ongoing — National Polytechnic Institute of Cambodia (NPIC) *(2019 – 2026)*
**Robotics & Embedded Systems Instructor *(Dec. 2023 – Present)* · Lead Software Engineer, Team NPIC01 *(2025 – Aug. 2026)* · B.Tech. Electronic Engineering *(2019 – 2023)***

- **Team NPIC01 (1st Place Cambodia · ABU Robocon 2026 Hong Kong):** Architected ~80% of the dual-robot software stack (ROS 2, C++, Python, STM32H7) — integrating Livox Mid-360 LiDAR with `FAST-LIO2` / `Point-LIO` on Jetson AGX Orin, `50 Hz` LTV-MPC driving a `3.5 m/s` holonomic base, dual-RealSense TensorRT YOLOv8 (`3–8 ms`), `1 kHz` STM32H7 FreeRTOS CAN FD fuzzy-PID firmware, and a touchscreen mission-control UI.
- **Swerve-Drive, Odometry & Embedded Firmware:** Built the `SWERVExLAB` omnidirectional platform (ROS 2, STM32 F4/F7/H7, Teensy 4.1 micro-ROS, S-Curve & Trapezoidal profiling, EKF / SR-UKF) and mentored Robocon Cambodia teams (3rd Place 2024 · 8th Place 2025).
- **B.Tech. Thesis (Grade A):** *Mobile Robot Navigation Optimization Based on A3C Learning* — Mecanum mobile robot on Jetson Xavier NX with 2D LiDAR, IMU, wheel encoders, GMapping SLAM, AMCL, DWA, and A3C reinforcement learning evaluated in Gazebo and real indoor/outdoor trials.

---

### Real Hardware & Competition Systems

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/swerve_chassis.jpg" alt="4-WIS Swerve Chassis with Jetson AGX Orin" width="100%" /><br/>
      <sub><b>4-WIS Swerve Drive Platform</b> · Jetson AGX Orin · Custom Swerve Modules · Onboard Control UI</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/r2_arena.jpg" alt="Team NPIC01 R2 on Robocon 2026 Arena" width="100%" /><br/>
      <sub><b>Team NPIC01 R2 — Robocon 2026</b> · Autonomous Arena Deployment · 1st Place Cambodia</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/r2_avionics.jpg" alt="R2 Avionics, RealSense and Mission UI" width="100%" /><br/>
      <sub><b>R2 Avionics &amp; Perception Stack</b> · Intel RealSense · STM32H7 CAN FD · Touchscreen Mission UI</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/npic01_r1_r2_champions.jpg" alt="Team NPIC01 R1 and R2 Champion Robots with 1st Place Gold Medals" width="100%" /><br/>
      <sub><b>Team NPIC01 R1 &amp; R2 — Dual Champion Robots</b> · 1st Place, 13th Cambodia National Robotic Competition 2026</sub>
    </td>
  </tr>
</table>

---

### Technology Stack

<div align="center">

**Languages & Scientific Computing**  
![C](https://img.shields.io/badge/C-161B22?style=for-the-badge&logo=c&logoColor=A8B9CC)
![C++](https://img.shields.io/badge/C++17%2F20-161B22?style=for-the-badge&logo=cplusplus&logoColor=659AD2)
![Python](https://img.shields.io/badge/Python-161B22?style=for-the-badge&logo=python&logoColor=3776AB)
![Bash](https://img.shields.io/badge/Bash-161B22?style=for-the-badge&logo=gnubash&logoColor=4EAA25)
![LaTeX](https://img.shields.io/badge/LaTeX-161B22?style=for-the-badge&logo=latex&logoColor=2DD4BF)

**Robotics, Control & Edge Perception**  
![ROS 2](https://img.shields.io/badge/ROS%202-161B22?style=for-the-badge&logo=ros&logoColor=38BDF8)
![PyTorch](https://img.shields.io/badge/PyTorch-161B22?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![NVIDIA CUDA & TensorRT](https://img.shields.io/badge/CUDA%20%26%20TensorRT-161B22?style=for-the-badge&logo=nvidia&logoColor=76B900)
![OpenCV](https://img.shields.io/badge/OpenCV-161B22?style=for-the-badge&logo=opencv&logoColor=5C3EE8)
![CMake](https://img.shields.io/badge/CMake-161B22?style=for-the-badge&logo=cmake&logoColor=4EA8DE)

**Embedded Systems, Hardware & DevOps**  
![STM32](https://img.shields.io/badge/STM32%20F4%2FF7%2FH7-161B22?style=for-the-badge&logo=stmicroelectronics&logoColor=38BDF8)
![PlatformIO](https://img.shields.io/badge/Teensy%20%2F%20PlatformIO-161B22?style=for-the-badge&logo=platformio&logoColor=FF7F00)
![Ubuntu](https://img.shields.io/badge/Ubuntu-161B22?style=for-the-badge&logo=ubuntu&logoColor=E95420)
![Linux](https://img.shields.io/badge/Linux-161B22?style=for-the-badge&logo=linux&logoColor=FCC624)
![Docker](https://img.shields.io/badge/Docker-161B22?style=for-the-badge&logo=docker&logoColor=2496ED)
![Git](https://img.shields.io/badge/Git-161B22?style=for-the-badge&logo=git&logoColor=F05032)

</div>

---

### Selected Systems & Quantitative Benchmarks

| System | Stack | Verified Performance |
|---|---|---|
| **Wheel-Feasible Swerve LTV-MPC** | ROS 2 · C++17 · Eigen3 · ADMM-QP | `50 Hz` MPC (`0.85 ms` solve) + `1 kHz` MCU loop; `1.6–10.7 mm` mean CTE at `1.5 m/s`; removes `81%` box-constraint saturation |
| **Team NPIC01 — ABU Robocon 2026** | ROS 2 · Livox Mid-360 · Jetson AGX Orin · STM32H7 | `FAST-LIO2` / `Point-LIO` LIO, `50 Hz` LTV-MPC (`3.5 m/s` base), dual-RealSense TensorRT YOLOv8 (`3–8 ms`), `1 kHz` CAN FD |
| **Crop–Weed Stem Localization** | PyTorch · CUDA · TensorRT · ROS 2 · Jetson Orin | `3.14M`-param single-stage net (`85.0%` mIoU, `69.9%` weed IoU, `7.2 px` error) vs. `>100M`-param baseline; `40.6 FPS` on Orin NX |
| **Swerve-Drive LQR Suite** | ROS 2 · C++20 · Eigen3 · RViz2 | 6-state `SE(2)` LQR with doubling DARE solver, Catmull–Rom splines, friction-limited profiles, 13 unit-test suites |
| **Full-Stack Swerve Platform** | ROS 2 · STM32 F4/F7/H7 · Teensy 4.1 · micro-ROS | End-to-end 2025 swerve stack: FreeRTOS CAN/FDCAN firmware, Fuzzy-PID, S-Curve profiling, micro-ROS Ethernet/UART bridge |

---

### Manuscripts & Research Outputs

1. **S. Eang**, T. Tom, K. Say, L. Leang, S. Srang, and D. Valy, *"Instance masks and learned stem points from one lightweight network for stem-targeted spraying,"* manuscript prepared for *Computers and Electronics in Agriculture (COMPAG)*, 2026.
2. **S. Eang**, D. Valy, and S. Srang, *"Real-time crop–weed segmentation and stem localization for tractor-mounted precision spraying,"* Abstract, *International Symposium on Life Mechatronics (LMS 2026)*, Phnom Penh, Cambodia, Dec. 2026.
3. **S. Eang**, *"Mobile Robot Navigation Optimization Based on A3C Learning,"* B.Tech. Thesis (Grade A), NPIC, 2023.

---

### Honors & Awards

- **National Representative of Cambodia** — ABU Robocon 2026, Hong Kong *(Aug. 2026)*
- **First Place** — 13th Cambodia National Robotic Competition, Team NPIC01 *(July 2026)*
- **Team Mentor** — Robocon Cambodia *(3rd Place 2024 · 8th Place 2025)*
