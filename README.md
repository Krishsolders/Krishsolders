<div align="center">

<!-- Animated Wave Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,45:1f4068,100:2e7d32&height=190&section=header&text=Krishna%20(%40Krishsolders)&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Robotics%20%26%20Control%20Systems%20Developer&descAlignY=60&descSize=18&animation=fadeIn" alt="Header Banner" />

<!-- Dynamic Typing Subtitle -->
<a href="https://github.com/Krishsolders">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=1000&color=58A6FF&center=true&vCenter=true&width=640&lines=ROS+2+Lyrical+%26+Gazebo+Sim+10+Architectures;Real-Time+PID+Control+in+Python%2C+C%2B%2B20+%26+Rust;Decoupled+Robotics+Simulation+%26+GCS+Tooling" alt="Typing SVG" />
</a>

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Krishsolders-181717?style=for-the-badge&logo=github)](https://github.com/Krishsolders)
[![ROS 2](https://img.shields.io/badge/ROS%202-Lyrical%20Luth-22314E?style=for-the-badge&logo=ros&logoColor=white)](https://docs.ros.org/)
[![Gazebo Sim](https://img.shields.io/badge/Gazebo%20Sim-10-F58113?style=for-the-badge)](https://gazebosim.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)

</div>

---

### 👨‍💻 About Me

I design and benchmark **modular robotics simulations and real-time flight control systems** — focused on clean software architecture, rigid-body physics fidelity, and comparing control loop performance across **Python (`rclpy`)**, **C++20 (`rclcpp`)**, and **Rust (`rclrs`)**.

---

### 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)

**Robotics, Simulation & UI**

![ROS 2](https://img.shields.io/badge/ROS%202-rclpy%20%7C%20rclcpp%20%7C%20rclrs-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo%20Sim-DART%20Physics-F58113?style=for-the-badge)
![PyQt5](https://img.shields.io/badge/PyQt5-GCS%20UI-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![Cargo](https://img.shields.io/badge/Cargo-ament__cargo-DEA584?style=for-the-badge&logo=rust&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

### 🚀 Featured Project

<div align="center">

#### [quadcopter-ros2-lyrical-modular](https://github.com/Krishsolders/quadcopter-ros2-lyrical-modular) &nbsp; [![Release](https://img.shields.io/github/v/release/Krishsolders/quadcopter-ros2-lyrical-modular?color=2e7d32&label=stable)](https://github.com/Krishsolders/quadcopter-ros2-lyrical-modular/releases/latest) [![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/Krishsolders/quadcopter-ros2-lyrical-modular/blob/main/LICENSE)

**A modular ROS 2 Lyrical + Gazebo Sim 10 quadcopter simulation with 4 rigid worlds (`mountain`, `city`, `forest`, `disaster`), a decoupled PyQt5 Ground Control Station, and live-swappable 50 Hz PID flight controllers.**

</div>

| Backend | Startup Latency | Control Period (`dt ± σ`) | Worst-case `dt` | Peak RSS | Concurrency Model |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Python (`rclpy`)** | `630.4 ms` | `20.00 ± 0.11 ms` | `20.31 ms` | `82.1 MB` | Single-threaded `rclpy.spin()` |
| **C++20 (`rclcpp`)** | **`339.8 ms`** | `20.00 ± 0.11 ms` | `20.25 ms` | `34.2 MB` | `MultiThreadedExecutor`, `mlockall`, `SCHED_FIFO`, CPU affinity |
| **Rust (`rclrs 0.8`)** | `340.5 ms` | **`20.00 ± 0.08 ms`** | **`20.21 ms`** | **`31.2 MB`** | Dedicated `std::thread`, lock-free `AtomicU64`, zero GC |

---

### 📈 GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Krishsolders&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Krishsolders&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Krishsolders&theme=tokyonight&hide_border=true&background=0d1117" alt="GitHub Streak" />
</div>

<!-- Animated Wave Footer -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,45:1f4068,100:2e7d32&height=110&section=footer" alt="Footer Banner" />
