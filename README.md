# Sensor Fusion for Autonomous Driving
**Academic Project — Ravensburg-Weingarten University (RWU), Germany**
*Oct 2025 – Jan 2026 | M.Sc. Mechatronics*

---

## Overview
Two-part project investigating sensor perception and fusion techniques for autonomous driving, using the **RWU SensorFusionFog dataset**.

---

## Task 1 — Influence of Fog on LiDAR & RADAR
📄 `Task1_Influence_of_Fog_on_LiDAR_RADAR.pdf`

**Objective:** Quantify how fog degrades sensor performance across LiDAR and RADAR modalities.

**Key Findings:**
- Analysed **3M+ point cloud measurements** across varying fog densities
- LiDAR showed a **94.8% intensity drop** in dense fog conditions
- RADAR showed **0% degradation** — confirming its robustness in adverse weather
- Demonstrated why sensor redundancy is critical for safe autonomous driving

**Tools:** Python, Open3D, ROS2, RWU SensorFusionFog dataset

---

## Task 2 — Camera–LiDAR Sensor Fusion
📄 `Task2_Sensor_Fusion_Camera_LiDAR.pdf`

**Objective:** Build a fusion pipeline combining camera and LiDAR for 3D object detection.

**Key Results:**
- Implemented **YOLOv8** for 2D object detection on camera frames
- Projected 3D LiDAR point clouds onto 2D image plane using calibration matrix
- Achieved **2.40 m median distance error** across 98 detections
- Full camera–LiDAR extrinsic/intrinsic calibration pipeline

**Tools:** Python, YOLOv8, OpenCV, NumPy, ROS2, PCL

---

## Skills Demonstrated
`LiDAR` `RADAR` `Sensor Fusion` `YOLOv8` `OpenCV` `ROS2` `Python` `Point Cloud Processing` `Autonomous Driving` `Calibration`

---

## Author
**Yash Sachitanand Dongre**
M.Sc. Mechatronics — RWU Weingarten, Germany
[LinkedIn](https://www.linkedin.com/in/yash-dongre-/) | [Portfolio](https://yashstudy2025-collab.github.io)
