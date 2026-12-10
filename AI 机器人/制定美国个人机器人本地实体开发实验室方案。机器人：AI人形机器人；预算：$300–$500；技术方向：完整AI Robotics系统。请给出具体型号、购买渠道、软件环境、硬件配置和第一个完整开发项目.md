chatgpt prompt: 制定美国个人机器人开发实验室方案。机器人：AI人形机器人；预算：$300–$500；技术方向：完整AI Robotics系统。请给出具体型号、购买渠道、软件环境、硬件配置和第一个完整开发项目。

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


# **美国个人 AI Robotics Lab 完整建设方案**



推荐方案：$1,500 预算

90 天专业级开发



我的建议是：建立一个以 **NVIDIA Jetson Orin Nano Super 为 AI 核心、Raspberry Pi 5 为机器人控制节点、ESP32 为实时执行控制器** 的个人机器人实验室。

你的目标是同时覆盖：

1. AI 移动机器人（AMR）
2. 人形机器人基础技术（Humanoid）
3. AI 机械臂（Robotic Arm）
4. 自主 AI Agent 机器人
5. ROS 2、SLAM、Computer Vision、VLA/VLM
6. NVIDIA Isaac Sim 仿真与机器人开发

**重要设计原则：** $1,500 不足以购买真正的高性能人形机器人和工业机械臂，但足以建立专业级的机器人研发平台，并通过模块化硬件覆盖这四个方向。

另外，你目前的 Windows 电脑没有 NVIDIA RTX 独立显卡，因此我会把本地机器人计算和 Isaac Sim 仿真分开设计，避免购买之后无法运行。

## **一、总体架构：一个实验室，三个机器人开发平台**

[Getting Started with NVIDIA® Orin Nano Super and ZED | Stereolabs](https://images.openai.com/static-rsc-4/X2-U_U4NSDk0ALlz2P_YCI2sur24jy76q51xt-vQco0DJ_wZSOt_L9GNCY4W0EV795YCsFZ2WSCLbA9kVN0SRxZo2l1B_7xRhXHUEYVYm4Lvx_tTwWhRVTbsN2q76guidGCZtT3UqVyUsp9aQ4P6YXlh2Kwrovsbh6qTp1bznRs?purpose=inline)

[Seeed Studio SO-ARM101 Low-Cost AI Arm Servo Motor Kit Pro for LeRobot  – OpenELAB Technology Ltd.](https://images.openai.com/static-rsc-4/wxizsswY4nuZGBhImWnWOJKYSza4_B0jw4lrMd6TPUjFyFCzwJPb8E3OceB22qYJyEyqVyj2H5MFzK8ufj1XNL1-XZUOqfjHoPP98Ohv3JEsiVp9QebFYkIL_urPdp0IJNi_jYDl8cYI7s5-ZM-HiKXYe7g2ovE_kGRU6Uf73m8?purpose=inline)

[Unboxing and review--ROSMASTER R2 Ackermann structure Robot](https://images.openai.com/static-rsc-4/hdwhAG8JSbbebVb3o2enluqv1DvetrMJZDTE9oXvSV_1vanc9wT6RSxRH3W9lxqdH8ucz49boGHp1IatpEFK-Kj9tI7GY5kDRrfvCdBmiHcG3FIa8mWd_BuRRkbMSv5Qs7VpwoUp6CRt1Bynz5bJt5GZFcMWhrKdFAAVWVqEDt0?purpose=inline)

9

我建议把实验室分为三个相互配合的部分：

AI 计算中心

# **Jetson Orin Nano Super**

CUDA · TensorRT · YOLO · VLM · ROS 2

[SO-ARM101 6 DoF Roboterarm – Kompatibel mit LeRobot & KI - Eckstein S, 399,00 €](https://images.openai.com/static-rsc-4/XHV2JMROan4a0YXo26G2Dx1He2jjefCrfFUMwRISz53NdaVEmcVCDDfcn02kN59uRLSeBmZJptzIsUFfhCk_MDjQfj2e8o0DLnqVgw6kp-e4AL28sftuK7C6yd1fCuqj2RyAXt2QtPxiHjOdPbpkHNwamXENOE0YLTNndP_B79M?purpose=inline)

**平台 A：机械臂**

抓取、关节控制、模仿学习、LeRobot

[Wheeltec 4WD ROS Kit: Complete gids voor autonome robotica  – OpenELAB Technology Ltd.](https://images.openai.com/static-rsc-4/K5WsCXPGmtvvope4kt8qbsSZq1oIok7RsNxgDOHfTReq4-JEkucUE2qROEhVQeyXQQmJYu_ps2ehCfJk5Ea6QSCeoAH-RlkpOrypYz6qsaOEaUlSx9wdGjLEYl2wgD5YRdhb8gwyvYaMvR3U8WHaqcEsXS8638cZ5Zv3RNMS2tc?purpose=inline)

**平台 B：移动机器人**

SLAM、Nav2、自主导航、避障

[ESP32 NodeMCU Development Board](https://images.openai.com/static-rsc-4/jNeRa8cYLhGOU4sk3_8xa4HwFJcFjpzGICSOF-nxJu0Qqcw48ex5SwTBK3FfPkp18iGc8Jhn91rdEf2GhLohulWTXQKwO6WwYRwlS6JeB4Zpi_KDG4I6daVETBH_ij95CjIJVdnuEkemk6jyEIjK4Bac5rVLszaVGwjh18HJskM?purpose=inline)

[b2b.berrybase.de](https://b2b.berrybase.de/Dev-Boards/ESP8266-/-ESP32-/-D1-Mini/Boards/ESP32-NodeMCU-Development-Board/?utm_source=chatgpt.com)

**平台 C：实时控制器 ESP32**

PWM、电机、编码器、传感器、紧急停止

人形机器人方向先不购买昂贵的人形机器人本体，而是学习其核心技术：

- 机械臂：关节运动学、轨迹规划、抓取。
- 移动底盘：定位、导航、避障。
- AI：视觉感知、自然语言指令、动作决策。
- 仿真：Isaac Sim、Gazebo、URDF。

这四部分是以后进入人形机器人研发的基础。

## **二、$1,500 采购清单**

我把预算分为三个优先级：必须购买、机器人执行机构、后续升级。

### **A. 核心计算平台**

[Getting Started with NVIDIA® Orin Nano Super and ZED | Stereolabs](https://images.openai.com/static-rsc-4/X2-U_U4NSDk0ALlz2P_YCI2sur24jy76q51xt-vQco0DJ_wZSOt_L9GNCY4W0EV795YCsFZ2WSCLbA9kVN0SRxZo2l1B_7xRhXHUEYVYm4Lvx_tTwWhRVTbsN2q76guidGCZtT3UqVyUsp9aQ4P6YXlh2Kwrovsbh6qTp1bznRs?purpose=inline)

**NVIDIA Jetson Orin Nano Super 8GB**

# **$399**

Micro Center / SparkFun

- 67 TOPS AI 峰值算力
- CUDA、TensorRT
- 机器人 AI 主机

[Micro Center 购买](https://www.microcenter.com/product/691058/nvidia-jetson-orin-nano-super-developer-kit?utm_source=chatgpt.com) · [SparkFun 购买](https://www.sparkfun.com/nvidia-jetson-orin-nano-developer-kit.html?utm_source=chatgpt.com)

[SSD M.2 Samsung 980 500GB NVMe PCIe Gen3 - MZ-V8V500B/AM](https://images.openai.com/static-rsc-4/ordulYDgro7TQgZZ9SgzXxTmaJZd7-HLsx-RiIWohh9Lf2IBvRkX4Fuppo1gPMxveaS6Cymz8X063dZzgHVM5KK9mMlfyq2JHUj0kNS_MWDKL4XFUIPlJAuxMkQQEpNbtBqIyYq2yVdyOboSN-dZMQbiFPZNn8d2v9s_NfMtYBQ?purpose=inline)

**WD Blue SN580 500GB NVMe 或同级**

## **$40–55**

Amazon / Best Buy

- ROS 2 工作空间
- 模型、数据集、Docker 镜像
- 注意确认 M.2 规格兼容

[Thẻ Nhớ MicroSDXC Samsung Pro Plus U3 A2 128GB 180MB/s With Reader MB-MD128SB/WW](https://images.openai.com/static-rsc-4/F0N69Jxl72rdZofq2HlazMFsJx5ayW4nqgVyuYV4tnwncPfIu1ulRjh2B0Np2pZYdO6WsjSabEaRwVh56KNw4HarKJ-HV7Vdend2URaWs1D_QFoy0xUtZADHXcYs77pttKmk0PxG7HRxcPtwzcF3WQSZCx7uD59GrsAQf5YuM48?purpose=inline)

**Samsung PRO Plus 128GB microSD**

## **$15–22**

Amazon / Best Buy

\- 系统安装与恢复备用

Jetson 的官方规格是 8GB LPDDR5、102GB/s 内存带宽、最高 67 TOPS，并支持外接 NVMe。

[image](https://www.google.com/s2/favicons?domain=https://developer.nvidia.com\&sz=32)

NVIDIA Developer+2



### **B. 机械臂平台**

[Seeed Studio SO-ARM101 Pro Assembled Kit - LeRobot Compatible 6DOF Robotic Arm](https://images.openai.com/static-rsc-1/RYlS0PNS29-d1nfoh9P-P0dG7kGqkmKC1FLWtrd78ebkinVu4BqGrbEq3PqbnOtK8J9RItJ7qzJwlrvmMinGTEWnirhdnZVZHi1LDbxVK-w)

**Seeed Studio SO-ARM101 Pro Assembled Kit**

# **$399.00**

Micro Center

- 6 轴机械臂开发套件
- 兼容 Hugging Face LeRobot
- 用于模仿学习和机械臂控制

[查看美国购买页面](https://www.microcenter.com/product/713942/seeed-studio-so-arm101-pro-assembled-kit-lerobot-compatible-6dof-robotic-arm?utm_medium=feed\&utm_source=chatgpt.com)

这套机械臂非常适合你的专业开发目标。它可以让你研究：

- Forward Kinematics（正运动学）
- Inverse Kinematics（逆运动学）
- Joint Trajectory Planning（关节轨迹规划）
- Imitation Learning（模仿学习）
- Vision-based Manipulation（视觉抓取）

官方开发资料：[Hugging Face LeRobot GitHub](https://github.com/huggingface/lerobot?utm_source=chatgpt.com)。

### **C. 移动机器人平台**

[Yahboom MSPM0 Smart Robot Car Aluminum Alloy Chassis Kit-- Four-wheel drive - RobotShop](https://images.openai.com/static-rsc-4/JRCJldxxViWndbkYB5Y899eFQgPpVnGfd96v4Gief1XlR_rUfyB54upNWnNivFRCOyxCsWFBSUVakkiT5qDz0eCKvbXP6reXLAainB5cJEZyL88M2olVA9nJHayn8NqcFwhm98neApVpwiX7BjOMgIkkeEyfZOqpJ1l6fBUWQWE?purpose=inline)

[QHPLAY Slamtec RPLIDAR A1M8 Lidar Sensor 2D 360 Degree India | Ubuy](https://images.openai.com/static-rsc-4/Oo1btjnJO7Qv0kN601hQbdZUoN9PcfIxOxR8kOKGpMtZkYEjEjvffilY8CP2i-Bjh7TOBVpDm21_4gr9utDKp91igdxkJUq010hWpBFGcM50U3Rwx8f0_vd9INE5RoL5BLXncqJ6EPQ7AzOiZLzETISrORcP98E7Ai2E8m8XS7Y?purpose=inline)

[How to use Two Camera Modules with Raspberry Pi 5](https://images.openai.com/static-rsc-4/vGcHXJLWceTCAEg-l12qWvAGeF5hjK2-DtqqrVZKqW656XLosl3cfPXapezdOKUqVhqJbOVgrVgKgxZvXYazD-OeeqY7kft4Go3Ugfwc7KQgsHLga15FwI7mSNuPP0gS3J6Iu7CreZA0nZGIPeOMhUqIX-1Ez8gGOIwRPDyDWdY?purpose=inline)

6

| 硬件   | 推荐型号                                      | 预算       |
| ---- | ----------------------------------------- | -------- |
| 移动底盘 | 4WD 金属底盘，带编码器电机                           | $65–85   |
| 激光雷达 | SLAMTEC RPLIDAR A1M8                      | $100–130 |
| 摄像头  | Raspberry Pi Camera Module 3 或 USB Camera | $34–40   |
| 控制器  | ESP32 DevKitC                             | $12–18   |
| 电机驱动 | TB6612FNG 双路驱动板                           | $8–15    |
| 电池   | 2S 锂电池组及保护板                               | $35–50   |
| 电源转换 | 5V/12V DC-DC 稳压模块                         | $20–30   |
| 紧急停止 | 机械式 E-Stop 开关                             | $10–15   |

RPLIDAR A1 支持 360° 扫描、约 0.15–12 米测距，适合入门移动机器人建图。

[image](https://www.google.com/s2/favicons?domain=https://www.slamtec.com\&sz=32)

slamtec.com



### **D. 其他配件**

| 配件              | 预算     |
| --------------- | ------ |
| Jetson 散热、电源及支架 | $20–30 |
| USB 数据线、杜邦线、接头  | $15–20 |
| 机器人固定架、螺丝       | $10–15 |
| 电源保险丝、接线端子      | $10–15 |

## **三、最终预算分配**

以下按采购目标价计算，实际结账前应核对库存、运费和税费。

| 类别                     | 预算         |
| ---------------------- | ---------- |
| Jetson Orin Nano Super | $399       |
| NVMe + microSD         | $65        |
| SO-ARM101 机械臂          | $399       |
| 4WD 底盘                 | $75        |
| RPLIDAR A1             | $110       |
| Camera                 | $35        |
| ESP32                  | $15        |
| 电机驱动                   | $12        |
| 电池                     | $40        |
| 电源转换                   | $25        |
| 安全开关                   | $12        |
| 线材、支架及配件               | $45        |
| **硬件小计**               | **$1,232** |
| 税费及价格浮动预留              | $120       |
| **总计**                 | **$1,352** |
| **剩余预算**               | **$148**   |

总预算控制

# **$1,352**

预算上限 $1,500

剩余 $148

**我的建议：不要在第一批采购中再买 Raspberry Pi 5。** Jetson 本身能够运行 ROS 2 和 AI，ESP32 可以承担实时电机控制。先把钱投入机械臂、移动底盘和传感器。

等第二阶段再加入 Raspberry Pi 5 作为独立 ROS 2 节点。这样更符合 $1,500 的预算。

## **四、硬件接线架构**

这是整个实验室最重要的部分。建议把 AI 计算、电机执行和传感器分开供电、分开控制。

[Autonomous Car Robot Build](https://images.openai.com/static-rsc-4/CR8yuiFw43fz5SjUUN2ROVe2ca-HWirVJZEUBvgFjNPLTk36lQyrL_oPa2JlwPXLn0_dSKN7y5lHvIBq3iP4VN2NNlJ2w1OIh5IHZY8Vhf_uLN2n3KE_g8Erbic5MFLbIFQyY3CD9xP7qMsq3GizRZn2FdUXwWRPeEurEVPxc6Q?purpose=inline)

[scferro.github.io](https://scferro.github.io/projects/00-autonomous-rc-car?utm_source=chatgpt.com)

### **1. 移动机器人接线**

```
             Jetson Orin Nano
                    |
          +---------+----------+
          |         |          |
       USB Camera  USB       Ethernet
                    |
                ESP32 MCU
                    |
             PWM / GPIO
                    |
              Motor Driver
               TB6612FNG
                /       \
          Left Motors  Right Motors

RPLIDAR A1 -------- USB/UART Adapter
                    |
                  Jetson

Battery
  |
  +---- Motor Driver (Motor Power)
  |
  +---- DC-DC 5V ---- ESP32 / Sensors
  |
  +---- Separate regulated supply ---- Jetson
```

注意以下几点：

- 电机不能直接接 Jetson GPIO。
- 电机电源和 Jetson 电源分开。
- ESP32 与 Jetson 通过 USB Serial 通信。
- ESP32 与电机驱动器之间使用 PWM、方向控制信号。
- 所有低压控制电路需要共地，但不能把不同电压输出直接连接。
- 紧急停止开关应切断电机供电，不能只依赖软件停止。
- Jetson 供电必须使用符合开发套件规格的电源。

### **2. 机械臂接线**

```
Jetson Orin Nano
       |
     USB
       |
SO-ARM101 Controller
       |
  Servo / Joint Motors
       |
  6-DOF Robotic Arm

Separate 12V Power Supply
       |
  Arm Power System
```

SO-ARM101 应使用套件规定的独立电源和控制接口，不要用 Jetson 的 GPIO 给机械臂供电。

### **3. 网络架构**

**实验室网络**

**Windows 开发电脑**

VS Code / GitHub / Python / Web Dashboard

Wi-Fi / Ethernet

**Jetson AI 主机**

ROS 2 DDS / Docker / AI Inference

**ESP32**

串口控制

**SO-ARM101**

机械臂控制

建议：

- Jetson 和 Windows 电脑放在同一局域网。
- ROS 2 使用 DDS 通信。
- ESP32 使用 USB Serial 或 micro-ROS。
- 远程管理 Jetson 使用 SSH。
- 代码使用 GitHub 管理。

## **五、软件环境安装方案**

这里特别注意你的 Windows 电脑没有 NVIDIA RTX 显卡。

我建议采用以下分工：

| 设备         | 操作系统                         | 主要用途            |
| ---------- | ---------------------------- | --------------- |
| Windows PC | Windows 11                   | VS Code、开发、远程管理 |
| Jetson     | JetPack 6.2.x / Ubuntu 22.04 | ROS 2、AI 推理     |
| ESP32      | ESP-IDF                      | 电机、传感器控制        |
| 云 GPU      | Ubuntu Linux                 | Isaac Sim 仿真    |

### **1. Jetson 软件环境**

建议采用 JetPack 6.2 系列及其对应的 Ubuntu 22.04 环境。NVIDIA JetPack 包含 CUDA、TensorRT、cuDNN 等 AI 计算组件。

[image](https://www.google.com/s2/favicons?domain=https://developer.nvidia.com\&sz=32)

NVIDIA Developer+1



**Jetson 安装顺序**

1. 安装 JetPack 6.2.x
2. 配置 NVMe SSD
3. 安装 ROS 2 Humble
4. 安装 OpenCV
5. 配置 CUDA / TensorRT
6. 安装 Docker
7. 配置 YOLO 和视觉识别
8. 建立 ROS 2 工作空间

JetPack 6.2.2 官方资料：[NVIDIA JetPack 6.2.2](https://developer.nvidia.com/embedded/jetpack-sdk-622?utm_source=chatgpt.com)

ROS 2 Humble 对应 Ubuntu 22.04，是这套 Jetson 环境的合理选择。

初始命令：

```
sudo apt update
sudo apt upgrade -y

sudo apt install -y \
  git curl wget vim \
  python3-pip python3-venv \
  build-essential cmake \
  net-tools

sudo apt install -y \
  ros-humble-desktop \
  ros-dev-tools

source /opt/ros/humble/setup.bash
```

建立工作空间：

```
mkdir -p ~/robot_ws/src
cd ~/robot_ws

colcon build

source install/setup.bash
```

### **2. 推荐软件技术栈**

**第一层：机器人操作系统**

ROS 2 Humble

rclpy

rclcpp

Nav2

TF2

**第二层：机器人感知**

OpenCV

YOLO

PointCloud

SLAM Toolbox

RTAB-Map

**第三层：AI 计算**

CUDA

TensorRT

PyTorch

ONNX

VLM

**第四层：机器人智能体**

Python

LangGraph

LLM API

Tool Calling

VLA

**第五层：仿真与部署**

Gazebo

Isaac Sim

Docker

GitHub

RViz2

### **3. Isaac Sim 怎么解决？**

你的 Windows 电脑暂时不适合本地运行完整 Isaac Sim

这是需要特别注意的地方。

NVIDIA 当前 Isaac Sim 官方硬件要求中，最低配置已经达到 RTX 4080、16GB VRAM、32GB 系统内存。复杂场景需要更高配置。

[image](https://www.google.com/s2/favicons?domain=https://docs.isaacsim.omniverse.nvidia.com\&sz=32)

docs.isaacsim.omniverse.nvidia.com+1



因此我建议：

| 方案        | 运行位置                   | 用途        |
| --------- | ---------------------- | --------- |
| Gazebo    | Jetson / Windows 电脑    | 90天主要仿真   |
| RViz2     | Windows 电脑远程显示或 Jetson | ROS 2 可视化 |
| Isaac Sim | 云 GPU                  | 高质量物理仿真   |
| Isaac Lab | 后期云 GPU                | 机器人强化学习   |

官方云端部署说明：[Isaac Sim Cloud Installation](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/index.html?utm_source=chatgpt.com)。

**我的建议：前 60 天先使用 Gazebo，不要把预算花在购买昂贵 RTX 工作站上。** 等实际项目需要时再租云 GPU。

## **六、90 天专业级开发计划**

目标不是单纯安装软件，而是在 90 天内完成三个真实机器人项目，并让它们共用一套 AI Robotics 软件架构。

# **Day 1–30：建立研发环境**

第一阶段

[Jetson Isaac ROS Visual SLAM Tutorial](https://images.openai.com/static-rsc-4/trROLxBQPiVYkHcBwW0O_pJ1K16Y6jAT_MnTOGL5EHY6p-oQfi2eAJHJflLdzgHrFxEiMgzyxFepJGIPewQkBV2WPFW418nFIlBVtHYncqCM8_rcfKR6HSTfawFpyBfzDd22-VXBlpHy3pjBHTRwGm5OFoIF-RpWeZKAljtn5Ag?purpose=inline)

[nvidia-ai-iot.github.io](https://nvidia-ai-iot.github.io/jetson_isaac_ros_visual_slam_tutorial/?utm_source=chatgpt.com)

**学习内容**

- Linux、Ubuntu、SSH
- Python、C++
- ROS 2 Node / Topic / Service / Action
- ROS 2 DDS
- URDF / Xacro
- RViz2 / Gazebo

**实践任务**

1. Jetson 安装 JetPack。
2. 安装 ROS 2 Humble。
3. 配置 ESP32。
4. 实现 ROS 2 与 ESP32 串口通信。
5. 建立机器人 URDF 模型。
6. 在 Gazebo 中运行虚拟机器人。

Day 30 验收：完成 ROS 2 通信和虚拟机器人运行。

# **Day 31–60：AI 移动机器人和机械臂**

第二阶段

[Hiwonder ROSOrin ROS2 Smart Car, Multimodal Large AI Model ChatGPT / G](https://images.openai.com/static-rsc-4/mea6qAL8QNPy49y1ZBEw-tiUVKGcEMX2jW6iykhkk_r_8e0bBcwjp3JR7III5w7bf8adzKx9iMruRvPcWKBWbgmTZxL4x9pxO8E4nLXLG29yM3xZG66c-pnm0P1RmnB7-kC93ZFQzR0KqZXqK5mZve1aCBUS8Vmm5D9b9r5bNag?purpose=inline)

[Exploring the SO-ARM101: A Hardware-Optimized Platform - Hackster.io](https://images.openai.com/static-rsc-4/SwzNah9pjEIGJKlljAcQbglGIZLjBpMAFnIimGdLx-h6OkX1nXZVwHfSgfIX-FreeNWL8n2llkuc7QwIabTTrlVjfrFzlieodsDqXib2QRAcS-46trze3OYOYx0wXsir89MgUNfQik95QfPD1l2HkPI3PkohFOXFPnFwZa201G0?purpose=inline)

[Automated Mobile Robot | Object Detection & Robotic Arm](https://images.openai.com/static-rsc-4/x2bR4DktWfawILBEs_Rod2msRmpJF37eJMwxcktp54xuHvEkALzOnY6qPY1PHqjJeyxZ5hvpOt3bSQb543v7n3pRIfOsFzVsQUE1kPI6VAqaBY8T5VJ8zzGSxXvkmvZkyupAANkeXBP1ukIjBgS7jbzcZPzu76bNturnMsA4H_k?purpose=inline)

10

**学习内容**

- SLAM Toolbox
- Nav2
- RPLIDAR
- OpenCV
- YOLO
- 机械臂运动学
- LeRobot

**实践任务**

1. 组装四轮机器人。
2. 连接 LiDAR。
3. 实现 2D 地图构建。
4. 实现自主导航。
5. YOLO 实时物体识别。
6. SO-ARM101 关节控制。
7. 实现机械臂抓取简单物体。

Day 60 验收：移动机器人自主导航，机械臂能够完成基本抓取。

# **Day 61–90：自主 AI Agent 机器人**

第三阶段

[A park of androids and robot dogs will appear at the new AI faculty at Moscow State University](https://images.openai.com/static-rsc-4/EX2UyiRi1qhbs21yyaw_mjkhQm_Qhw03cqW7fJGE_IaIDbLbchUL8cR7H8V6EkpR7Di3ZuZPyDr7RO8jpot9bvhq-TbIX7kyM1bzM8fQU7G9CwJhoIdj_No0OxJNhFLARPRavAOdYXB9tiFIXs-KJ1yRf4wCmE2mqFrOXGLAMww?purpose=inline)

[www1.ru](https://www1.ru/en/news/2026/04/23/park-androidov-i-robosobak-poiavitsia-na-novom-fakultete-ii-v-mgu.html?utm_source=chatgpt.com)

**学习内容**

- LLM / VLM
- LangGraph
- Robot Task Planning
- Vision-Language-Action
- Docker
- Isaac Sim 基础

**实践任务**

1. 集成 LLM API。
2. 建立 LangGraph Agent。
3. 语音或文字指令转化为机器人任务。
4. AI 识别目标物体。
5. ROS 2 Action 执行导航任务。
6. 机械臂执行抓取。
7. 建立统一的机器人控制 Dashboard。

Day 90 验收：完成一个能够理解指令、识别目标、导航并执行抓取任务的 AI Robotics Demo。

## **七、项目代码目录结构**

建议从第一天就采用企业级项目结构，不要把所有代码放在一个 Python 文件中。

```
personal-ai-robotics-lab/
│
├── hardware/
│   ├── jetson/
│   ├── esp32/
│   ├── mobile_base/
│   └── so_arm101/
│
├── ros2_ws/
│   └── src/
│       ├── robot_description/
│       ├── robot_bringup/
│       ├── motor_controller/
│       ├── lidar_driver/
│       ├── camera_driver/
│       ├── slam_navigation/
│       ├── arm_controller/
│       └── robot_interfaces/
│
├── ai/
│   ├── computer_vision/
│   ├── object_detection/
│   ├── llm/
│   ├── vlm/
│   ├── langgraph_agent/
│   └── task_planning/
│
├── simulation/
│   ├── gazebo/
│   ├── isaac_sim/
│   └── urdf/
│
├── dashboard/
│   └── web_ui/
│
├── docker/
├── scripts/
├── tests/
└── README.md
```

建议使用 GitHub 管理，所有机器人模块都独立开发、独立测试。

## **八、90 天最终验收标准**

这五个项目是你的核心成果：

| 项目               | Day 90 目标       |
| ---------------- | --------------- |
| ROS 2 Robot      | 能够独立运行 ROS 2 节点 |
| AI Vision        | 能够识别不同物体        |
| Autonomous Robot | 能够自主建图和导航       |
| AI Robotic Arm   | 能够完成基本抓取        |
| AI Agent Robot   | 能够理解指令并调用机器人动作  |

最终演示效果：

## **AI Robotics Demo**

[Construction Digital Twin Robotic System | Research Equipment and Facilities](https://images.openai.com/static-rsc-4/QGGcXdT6gwZ1q_32dH5KQxwqcSZAsPbHESNt7xdCKQLB6-hCSxXO78xDbKZaR93ors1anXBaj0SOJ2Iu3Gbe8wawllSxKqwuoKu4XkPe5ON9Ee_vLgj6UvmdbP74TwC8j_pTnBmci76TdG0anxJH_cY-XLUfvSPx_7ZQ2qmGgH4?purpose=inline)

[polyu.edu.hk](https://www.polyu.edu.hk/largeequipment/large-research-equipment/info/ic0013/?utm_source=chatgpt.com)

**你对机器人说：**

"Find the red object and pick it up."

1. VLM 理解自然语言指令。
2. Camera + YOLO 识别红色物体。
3. ROS 2 计算目标位置。
4. Nav2 控制机器人移动。
5. 机械臂规划抓取轨迹。
6. 完成抓取并返回执行结果。

90 天目标项目

这将是一个非常有价值的 AI Robotics Portfolio 项目。

## **九、美国采购渠道**

建议优先考虑有明确型号、技术文档和售后支持的渠道。

| 商家           | 主要购买内容                       |
| ------------ | ---------------------------- |
| Micro Center | Jetson、Raspberry Pi、机械臂、电子配件 |
| SparkFun     | Jetson、传感器、开发板               |
| Adafruit     | ESP32、传感器、电机控制               |
| Seeed Studio | SO-ARM101、机器人硬件              |
| RobotShop    | LiDAR、机器人底盘                  |
| Amazon       | 线材、电源、通用配件                   |

官方资源：

- [NVIDIA Jetson](https://developer.nvidia.com/embedded/jetson?utm_source=chatgpt.com)
- [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/?utm_source=chatgpt.com)
- [SLAMTEC LiDAR](https://www.slamtec.com/?utm_source=chatgpt.com)
- [Hugging Face LeRobot](https://huggingface.co/lerobot?utm_source=chatgpt.com)
- [Gazebo Simulation](https://gazebosim.org/?utm_source=chatgpt.com)
- [ROS 2 Humble Documentation](https://docs.ros.org/en/humble/?utm_source=chatgpt.com)

## **十、我的最终建议：采购优先级**

不要一次性购买所有配件。按以下顺序采购，减少兼容性风险。

## **第一批：先买这三样**

优先采购

1. Jetson Orin Nano Super
2. SO-ARM101
3. ESP32 + 电机控制套件

**先验证 AI 计算、ROS 2 和机械臂通信。**

**第二批：移动机器人**

4. 4WD 底盘
5. RPLIDAR A1
6. Camera
7. 电池和电源模块

**验证 SLAM、Nav2 和自主导航。**

**第三批：升级**

8. Raspberry Pi 5 8GB，约 $175（参考 Micro Center 报价）
9. RealSense D435i，官方参考价 $334
10. 更高级的机械臂和 Isaac Sim 云 GPU

**逐步升级到视觉抓取、双计算节点和 VLA。**

有三个实际限制需要提前说明：

- $1,500 可以建立四个方向的研发基础，但不是完整人形机器人实验室。
- Jetson Orin Nano Super 8GB 不适合训练大型 VLA 模型；训练可以使用云 GPU。
- 90 天完成的是可演示的研发原型，不是安全认证的商业自主机器人。

**我的结论：** 先买 Jetson + SO-ARM101 + ESP32，不买 Raspberry Pi 5。用 $1,500 建立一个真正可以编程、控制、感知、导航和抓取的 AI Robotics Lab，比买很多开发板更有价值。
