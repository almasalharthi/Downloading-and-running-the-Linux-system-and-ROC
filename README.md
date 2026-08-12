# Downloading-and-running-the-Linux-system-and-ROC
 ROS 2 Humble Installation and Setup 🤖

## 📌 Project Overview

This project documents the installation, configuration, and verification of **ROS 2 Humble** on **Ubuntu 22.04 (Jammy Jellyfish)** using **Windows Subsystem for Linux (WSL)**.

The goal of this task was to successfully install ROS 2 Humble, configure the ROS 2 environment, and verify that the installation was working correctly.

---

## 🛠️ Environment

- **Operating System:** Ubuntu 22.04 LTS
- **Codename:** Jammy Jellyfish
- **Platform:** Windows Subsystem for Linux (WSL)
- **ROS Version:** ROS 2 Humble Hawksbill
- **Architecture:** amd64
- **Terminal:** WSL Ubuntu Terminal

---
<img width="1451" height="693" alt="23DA263D-171C-46D0-9E58-11336C4A3140" src="https://github.com/user-attachments/assets/cf3b75f5-ac43-4f4a-bd87-1b0b1b0310f8" />


<img width="4284" height="5712" alt="IMG_3754" src="https://github.com/user-attachments/assets/ddf17fd7-ac83-43e4-aa0d-0cfe62f4b0c1" />



## 🚀 Installation Steps

### 1. Update the System

First, the Ubuntu package lists were updated:

```bash
sudo apt update

Final results

ROS 2 Humble was successfully installed and configured on Ubuntu 22.04 running through WSL.

The final verification confirmed:

ROS 2 → Working
Distribution → Humble
Ubuntu → 22.04 (Jammy)
Environment → Successfully sourced


📸 Evidence
Screenshots were captured during the installation process to document:

Installation of required packages.
Configuration of the ROS 2 repository.
Successful installation of ros-humble-desktop.
Sourcing of the ROS 2 environment.
Successful execution of the ros2 command.
Final verification showing:




🎯 Conclusion
This task provided practical experience with installing and configuring ROS 2 Humble on a Linux environment using WSL.

The main challenges were related to repository configuration, command syntax, and differences in supported ROS 2 command-line options. These issues were resolved by correcting the commands and properly configuring the ROS 2 repository.

The final environment is ready for further ROS 2 development and robotics applications. 🤖🚀
