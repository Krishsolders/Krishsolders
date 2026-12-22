<div align="center">

# Hi, I'm Krishna (`@Krishsolders`) 👋

**Robotics & Control Systems Developer · ROS 2 · Gazebo Sim · Real-Time Flight Control**

Building modular robotic simulations and comparing real-time control loops across **Python**, **C++20**, and **Rust**.

[![GitHub Profile](https://img.shields.io/badge/GitHub-Krishsolders-181717?style=for-the-badge&logo=github)](https://github.com/Krishsolders)
[![ROS 2](https://img.shields.io/badge/ROS%202-Lyrical%20Luth-22314E?style=for-the-badge&logo=ros&logoColor=white)](https://docs.ros.org/)
[![Gazebo](https://img.shields.io/badge/Gazebo%20Sim-10-F58113?style=for-the-badge)](https://gazebosim.org/)

</div>

---

### 🔧 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS%202-rclpy%20%7C%20rclcpp%20%7C%20rclrs-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo Sim](https://img.shields.io/badge/Gazebo%20Sim-DART%20Physics-F58113?style=flat-square)
![PyQt5](https://img.shields.io/badge/PyQt5-GCS%20Dashboards-41CD52?style=flat-square&logo=qt&logoColor=white)
![Linux](https://img.shields.io/badge/Ubuntu%2026.04-Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### 🚀 Featured Projects

| Project | Description | Highlights |
| :--- | :--- | :--- |
| **[quadcopter-ros2-lyrical-modular](https://github.com/Krishsolders/quadcopter-ros2-lyrical-modular)** [![Release](https://img.shields.io/github/v/release/Krishsolders/quadcopter-ros2-lyrical-modular?color=2e7d32&label=)](https://github.com/Krishsolders/quadcopter-ros2-lyrical-modular/releases/latest) | Modular ROS 2 Lyrical + Gazebo Sim 10 quadcopter platform with 4 rigid worlds (`mountain`, `city`, `forest`, `disaster`) and a decoupled PyQt5 Ground Control Station | Swap 50 Hz PID flight controllers live across **Python (`rclpy`)**, **C++20 (`rclcpp`, `mlockall`, `SCHED_FIFO`)**, and **Rust (`rclrs 0.8`)** |
| **[learning](https://github.com/Krishsolders/learning)** | Early ROS 2 Python workspace featuring a custom `turtle_gui` package and launch files | Hands-on ROS 2 fundamentals, publishers/subscribers, and GUI control |

---

### 📊 Highlight: 50 Hz PID Controller Benchmark

From [`quadcopter-ros2-lyrical-modular` (v2.0.0)](https://github.com/Krishsolders/quadcopter-ros2-lyrical-modular/releases/tag/v2.0.0) — measured under 200 Hz IMU load:

| Backend | Startup | Loop Period (`dt ± σ`) | Peak RSS |
| :--- | :---: | :---: | :---: |
| **Python (`rclpy`)** | `630.4 ms` | `20.00 ± 0.11 ms` | `82.1 MB` |
| **C++20 (`rclcpp`)** | **`339.8 ms`** | `20.00 ± 0.11 ms` | `34.2 MB` |
| **Rust (`rclrs 0.8`)** | `340.5 ms` | **`20.00 ± 0.08 ms`** | **`31.2 MB`** |

---

<div align="center">

<sub>Always building, benchmarking, and learning robotics systems from first principles.</sub>

</div>
