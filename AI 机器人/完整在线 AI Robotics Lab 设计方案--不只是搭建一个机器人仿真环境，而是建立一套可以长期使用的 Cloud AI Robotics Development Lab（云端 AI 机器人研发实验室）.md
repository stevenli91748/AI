# **完整在线 AI Robotics Lab 设计方案**



ALL-IN-ONE 研发平台

$1,500 初始预算



这次我们不只是搭建一个机器人仿真环境，而是建立一套可以长期使用的 **Cloud AI Robotics Development Lab（云端 AI 机器人研发实验室）**。

你的 Windows 电脑没有 NVIDIA RTX 独立显卡，因此采用：

**Windows 11 + Cloud GPU + Browser Robotics Simulator + ROS 2 + Jetson + AI Agent**

这样不需要先购买昂贵的 RTX 工作站，就能学习和开发：

1. AI 移动机器人 AMR
2. 人形机器人 Humanoid
3. AI 机械臂 Robotic Arm
4. Vision-Language-Action（VLA）
5. LLM Robotics Agent
6. SLAM、Nav2、自主导航
7. NVIDIA Isaac Sim / Isaac Lab
8. 机器人远程控制和数字孪生

我的总体建议是：**80% 工作放在云端，20% 工作放在本地真实机器人。**

# **一、在线机器人实验室总体架构**

**Windows 11 开发终端**

Chrome · VS Code · GitHub · Python

Internet / SSH / HTTPS / WebSocket

**Cloud GPU**

NVIDIA RTX GPU

Isaac Sim / Isaac Lab

VLA / AI Training

**Cloud Robotics**

ROS 2 / Gazebo

MuJoCo / Nav2

Foxglove / RViz

GitHub / Docker / ROS 2 DDS

**本地机器人实验室**

Jetson Orin Nano · ESP32 · SO-ARM101 · LiDAR

## **二、需要注册的在线平台**

我把平台分成六组。不是每个都要付费，第一阶段可以用免费服务完成大部分工作。

## **1. 第一组：ROS 2 在线开发实验室**

最先注册

[Access to gazebo - General Support - The Construct ROS Community](https://images.openai.com/static-rsc-4/oF_3ASLbtjXew7Bs9WI3_X3NlyoPZEgmCf_8GCpWPEYKMNkeXv7JqyzrsHE5Z_oyVzX1NHeWh8wh5SqppbcYmeQqKPxyOfHu98Q2r07RnTOk5POaDXj4GY20mdKmH8lfeF98UOSRL2egu6A3mplPl2ZeJ2lNsf0XZE18t9TNnHw?purpose=inline)

**The Construct**

$0 免费起步

- 浏览器运行 ROS 项目
- ROS 2 教程
- Gazebo 仿真
- TurtleBot3 远程真实机器人实验

[注册 The Construct](https://www.theconstruct.ai/?utm_source=chatgpt.com)

付费 Learner：€39.97/月，含 2 CPU、4GB RAM、课程和 TurtleBot3 远程实验室。

[image](https://www.google.com/s2/favicons?domain=https://www.theconstruct.ai\&sz=32)

The Construct



**注册后先完成这些课程：**

1. Linux for Robotics
2. Python 3 for Robotics
3. ROS 2 Basics
4. URDF for ROS 2
5. ROS 2 Navigation
6. ROS 2 Manipulation

这是你整个实验室的基础。

## **2. 第二组：在线机器人仿真**

[Simulate the TurtleBot3     | Ubuntu](https://images.openai.com/static-rsc-4/MrUMLrFVM2y9y5f0iBdAL6pkBe8NUUMefsEy4yEwckGTdZOneZpTLbahcBRu-0z-82YZUZbEizTTE9jgZcQ7iREX0L6ILcVMlVKlTuC--wgWCFGQmv3O26rxL78Jj8sVkUpKoVrjIsf65JO-s0Zz9D27zYicAi00UJtXlfTuORE?purpose=inline)

**Gazebo**

免费

- 移动机器人
- 物理仿真
- 传感器模拟
- ROS 2 集成

[官方网站](https://gazebosim.org/?utm_source=chatgpt.com)

[NVIDIA GEAR-SONICとGEMでUnitree G1を動画から踊らせる｜Ryosuke Tajima](https://images.openai.com/static-rsc-4/JzY1Zl3pj_0VAaYk1Qo2FAmkBfcJCNWHWcqSJzC3dwtZAnef-QeF1HEhvslvWyMx7sSl_z66UtetQlBVHeyHpW7q2495JR53rDY2aKEwSvdfaBeeAvhprcX1M5mVsGh8OIXXC7eIeBUlSeUfFvhZ8fO3fgwPUqHYrkbGJyRtHpg?purpose=inline)

**MuJoCo**

免费开源

- 人形机器人
- 机械臂
- 动力学
- 强化学习

[官方网站](https://mujoco.org/?utm_source=chatgpt.com)

[Isaac Sim - Robotics Simulation and Synthetic Data Generation | NVIDIA Developer](https://images.openai.com/static-rsc-4/OXWCfuiVk-3wJVWTkEuE6Mo_aWnGjp3pdoU6d5EaDop1hvpo32-73jNuuq0rscpq8jmnJqzPEBJ6OwGoC9I9AN98pOfxJZjF1lP8tioAYW98PC5jJFFJTsSxxvSlKLTLFXhG0JHx2DfCLnimFJS4fx3AClVOnug8OX00hU3s59A?purpose=inline)

**NVIDIA Isaac Sim**

高级仿真

- RTX 视觉渲染
- 机器人数字孪生
- 合成数据
- ROS 2 Bridge

[官方网站](https://developer.nvidia.com/isaac/sim?utm_source=chatgpt.com)

[How Isaac Lab Accelerates Reinforcement Learning — Getting Started With Isaac Lab](https://images.openai.com/static-rsc-4/j6tK4tr8jTQl94WKXoZGdCFo15PR7_OB2SdH_PN0XxGzgZYytu1hNpWabwWOTxNKfcdbxKMJG8LmXooP44LRfX6Tlf6BhfVN3kUPyiJTS7tsos_JsXWcQmfaUxSL4uPJbhvY-NF7YvL0kSYZEjO3MmCEbgxo7fjYYLfWDrOU6oI?purpose=inline)

**NVIDIA Isaac Lab**

高级 AI 训练

- 强化学习
- 运动控制
- Humanoid
- 大规模并行训练

[官方网站](https://isaac-sim.github.io/IsaacLab/?utm_source=chatgpt.com)

**使用顺序：Gazebo → MuJoCo → Isaac Sim → Isaac Lab。**

不要一开始就研究 Isaac Lab。先掌握机器人运动学、ROS 2 和仿真，再进入强化学习。

## **3. 第三组：云端 GPU 实验室**

解决没有 RTX 显卡的问题

我建议使用两个平台分工。

[Quickstart — NVIDIA Brev](https://images.openai.com/static-rsc-4/OolVVGFZVG9Mp46wN0nbsLNcMX6EC58QyHNk3t2eKqp5yGBrAZE7DMMfvuoxNUx97oyxtYBDLq_3C9udLVd6wAvWkcpH2m3Z1xOF0bemO_HuvfekGIrdhKypJZ7LVxM3evlRsSCJxK6iFytmzhUlNEWiSSk22UqQIc4Q6BndYDc?purpose=inline)

**NVIDIA Brev**

- 云端 NVIDIA GPU
- Isaac Sim
- 远程桌面
- Jupyter Notebook

[创建 Brev 账户](https://brev.nvidia.com/?utm_source=chatgpt.com)

Isaac Sim 官方提供 Brev 云部署方法，可选择 L40S GPU 实例。

[image](https://www.google.com/s2/favicons?domain=https://docs.isaacsim.omniverse.nvidia.com\&sz=32)

Isaac Sim Documentation+1



[Interactive Development In HF Spaces · Hugging Face](https://images.openai.com/static-rsc-4/ZGG_6gu9EWm-FeJWzSHHyDjYmXTWBL1YbjYUow5WLLRb9-WoQjU-NvonkIzNk_Yh7UZrwSQQtNMxn85FkgO6HzWRTuzFRqfMMGAfO2kHH2U5K9hbra_2SV2d9vxFTuH0ivs5ntrqsRJS4Op5naLgISoQE5B6AVFAqfC1ar_3zSU?purpose=inline)

**Hugging Face**

- LeRobot
- VLA 模型
- 机器人数据集
- GPU Jobs
- 模型训练与发布

[注册 Hugging Face](https://huggingface.co/join?utm_source=chatgpt.com)

可使用免费 CPU 工作区；付费 GPU 按运行时间计费。官方列出的 T4 小型实例为 $0.40/小时，L40S 为 $1.80/小时。

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face+1



### **云 GPU 怎么选择？**

| GPU  | 用途              | 参考价格     |
| ---- | --------------- | -------- |
| T4   | 普通 AI 入门        | $0.40/小时 |
| L4   | 中等 AI 推理        | $0.80/小时 |
| A100 | 深度学习训练          | $2.50/小时 |
| L40S | Isaac Sim 云端工作站 | $1.80/小时 |

价格来自 Hugging Face 当前公开硬件价格表，实际资源可用性和计费以创建实例时显示为准。

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face



**我的云 GPU 使用策略**

- 普通 Python、ROS 2：不使用 GPU。
- YOLO：先使用本地 Jetson。
- LeRobot 训练：按需使用 HF GPU Jobs。
- Isaac Sim：使用云端 L40S。
- Isaac Lab 强化学习：根据训练规模选择更高显存 GPU。

# **$150**

建议首期云 GPU 消费上限，不是订阅费。

注意：GPU 实例停止后仍要检查磁盘、快照和其他持久化资源是否继续收费。Isaac Sim 云端可使用 SSH 和浏览器 VNC 访问，也可以暂停、恢复和销毁工作站。

[image](https://www.google.com/s2/favicons?domain=https://docs.nvidia.com\&sz=32)

Isaac Lab+1



## **4. 第四组：机器人 AI / VLA 实验室**

[LeLab Is Hugging Face’s New Browser-Based GUI for the LeRobot Ecosystem - Hackster.io](https://images.openai.com/static-rsc-4/3Y59m2Brgm0LTUSYgK8jvFvJGH_kQ5sQXlbFaK_8pHIN3N3jjpq61uCPoPjAn-zPyE8WJtoRTTG4ba2rXbbRmfhrt9flvcnMqX-spFTMR2RNaWVyqF0koVaRSzt5NW2aimtrj60BDCDVPvU9fWaz6bruiBjdmzLJEwD-B11UNWQ?purpose=inline)

[SmolVLA_0.5B--开源--HuggingFace--2025.6.2-CSDN博客](https://images.openai.com/static-rsc-4/B6YCzzrUiNAPi1LDj5mpWV2xsylsbO-_ILxj7kKrg8igQbqbR1rF6DzdDR1oFKABWwpA0GLzAJE5QWrlWRn5tE5A7ggYiwFu7ddwO6fMrzmhRjVb3WXq1gsHrkoTjXe11YZwhznYxnTM1IZ4paodMcwxpZbz2sWlZPN5z-yfSdw?purpose=inline)

[Vision-Language-Action Models: From Pixels and Instructions to Robot Actions - FeynmanWiki](https://images.openai.com/static-rsc-4/E2osaKD68aUORq1VE9cjzrYOCY1tsqdcMy9bdkRo32Vb2VCltXo-O8PWwM3NEG3eSzXM2h2XIxM_RjVeXf65udhjxX2uAgoubpcblqxgVnAKFovAC66iRzRG3hCFzb7NIGZ2fUMRM9C2VA7tQXd94Pmq-uDOXh-Ut9Ou365LG-U?purpose=inline)

11

这是我最希望你重点学习的方向。

**核心平台：Hugging Face LeRobot**

官方网站：

- [LeRobot 项目](https://huggingface.co/lerobot?utm_source=chatgpt.com)
- [LeRobot 官方文档](https://huggingface.co/docs/lerobot?utm_source=chatgpt.com)
- [GitHub 源代码](https://github.com/huggingface/lerobot?utm_source=chatgpt.com)

LeRobot 支持 SO-101、Unitree G1 等多种机器人，也支持数据采集、模仿学习、模型训练和部署。

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face+1



重点学习三个模型：

| 模型      | 学习目标          |
| ------- | ------------- |
| ACT     | 机械臂模仿学习       |
| SmolVLA | 视觉语言动作控制      |
| π₀      | 更高级的通用机器人动作策略 |

建议顺序：ACT → SmolVLA → π₀。

LeLab 是 LeRobot 的图形化界面，支持 SO-ARM101 的配置、遥操作、数据采集和云端训练。

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

LeRobot Guide · Hugging Face



## **5. 第五组：在线机器人监控和远程控制**

[Scaling Your Robotics Data Strategy | Foxglove](https://images.openai.com/static-rsc-4/LjPtoIBHPheiMcLbLtWyplQjrjxiBsInR16r1iy4UH-jT6dD1lkZF0Q3ba2jtqn9b9egUaykvRLwc-o3uLE1VmOCORMJa8DYFvnCJrj_4-Ok99VZ-qFHI8lqABIbI7TVKmj_-SHzSv58sRSaw4gIE__jSYIIx1DQ00HKWtjfa6U?purpose=inline)

**Foxglove**

免费计划

- ROS 2 Topic 实时监控
- 3D Point Cloud
- Camera 视频
- 机器人状态 Dashboard
- 远程机器人数据访问

[打开在线工作台](https://app.foxglove.dev/?utm_source=chatgpt.com)

个人免费计划包括 10GB 数据存储；Pro 计划 $20/月起。

[image](https://www.google.com/s2/favicons?domain=https://www.foxglove.dev\&sz=32)

Foxglove+1



还需要注册：

- [GitHub](https://github.com/?utm_source=chatgpt.com)：代码仓库。
- [VS Code](https://code.visualstudio.com/?utm_source=chatgpt.com)：开发工具。
- [Docker Hub](https://hub.docker.com/?utm_source=chatgpt.com)：容器镜像。

远程控制真实机器人时，建议使用 Tailscale 或 WireGuard 建立私有网络，不要把 ROS 2 DDS、SSH 或摄像头端口直接暴露在公网。

# **三、完整注册网站清单**

建议按这个顺序注册，不要一开始开通所有付费服务。

| 顺序 | 网站                                                                        | 账户用途                 | 初期费用   |
| -- | ------------------------------------------------------------------------- | -------------------- | ------ |
| 1  | [GitHub](https://github.com/signup?utm_source=chatgpt.com)                | 项目代码                 | 免费起步   |
| 2  | [The Construct](https://www.theconstruct.ai/?utm_source=chatgpt.com)      | ROS 2 在线实验室          | 免费起步   |
| 3  | [Hugging Face](https://huggingface.co/join?utm_source=chatgpt.com)        | LeRobot / VLA        | 免费起步   |
| 4  | [NVIDIA Brev](https://brev.nvidia.com/?utm_source=chatgpt.com)            | 云 GPU                | 按需付费   |
| 5  | [Foxglove](https://app.foxglove.dev/?utm_source=chatgpt.com)              | 机器人监控                | 免费起步   |
| 6  | [Google Colab](https://colab.research.google.com/?utm_source=chatgpt.com) | Python / AI Notebook | 免费起步   |
| 7  | [Docker Hub](https://hub.docker.com/?utm_source=chatgpt.com)              | 容器镜像                 | 免费起步   |
| 8  | [Tailscale](https://tailscale.com/?utm_source=chatgpt.com)                | 远程设备安全连接             | 个人免费方案 |

Google Colab 适合普通 Python、机器学习和小型 AI 实验，不建议将它当成 Isaac Sim 的主要云 GPU 工作站。

# **四、Windows 电脑环境配置**

你不需要更换 Windows 电脑，也不需要购买 RTX 显卡。

[Windows Terminal 使い方完全ガイド: 設定・カスタマイズから開発環境活用まで | 自分らしく生きる](https://images.openai.com/static-rsc-4/jFTHPPMf_Vp_w62b-a1zyvBRsIsXb8r5jdybjk9RJezHV8OfoLngAf9anPO6ASlbbLJC-aQW7vLvcaf5mdwqYc2SVFN4_CsJNFG8BNDwGfB2QvAddUuVAWZU85_ftUzPgOq0NlOhv-mFFFGjQ_hcTP0PqIzroNLLbzL-dN5ZobA?purpose=inline)

[daikun4.com](https://daikun4.com/windows-terminal-usage-guide/?utm_source=chatgpt.com)

## **1. Windows 安装基础工具**

| 软件             | 作用         |
| -------------- | ---------- |
| Windows 11     | 主操作系统      |
| WSL2           | Linux 开发环境 |
| Ubuntu 22.04   | ROS 2 环境   |
| VS Code        | 编程         |
| Docker Desktop | 容器管理       |
| Git            | 版本管理       |
| Chrome         | 在线机器人实验室   |

安装 WSL2：

```
wsl --install -d Ubuntu-22.04
```

然后进入 Ubuntu：

```
sudo apt update
sudo apt upgrade -y

sudo apt install -y \
  git curl wget vim \
  python3-pip python3-venv \
  build-essential cmake
```

## **2. 统一 ROS 2 环境**

因为你计划使用 Jetson Orin Nano Super（JetPack 6.x）连接真实机器人，我建议第一阶段统一使用：

**ROS 2 Humble**

第一阶段推荐

| 软件     | 版本       |
| ------ | -------- |
| Ubuntu | 22.04    |
| ROS 2  | Humble   |
| Python | 3.10     |
| C++    | C++17    |
| Gazebo | Fortress |
| OpenCV | 4.x      |
| Docker | 最新稳定版    |

这样云端开发环境与 Jetson 的 Ubuntu 22.04 环境更容易保持一致。

ROS 2 Humble 安装：

```
sudo apt update

sudo apt install -y \
  ros-humble-desktop \
  ros-dev-tools \
  python3-colcon-common-extensions

echo "source /opt/ros/humble/setup.bash" \
  >> ~/.bashrc

source ~/.bashrc

ros2 doctor
```

ROS 2 官方安装文档：[ROS 2 Humble Installation](https://docs.ros.org/en/humble/Installation.html?utm_source=chatgpt.com)。

注意：ROS 2 Jazzy 是更新的长期支持发行版，对应 Ubuntu 24.04。以后迁移到统一的 Ubuntu 24.04 环境时再升级，不建议初期混用不同发行版。

[image](https://www.google.com/s2/favicons?domain=https://repo.test.ros2.org\&sz=32)

ROS 2 Documentation: Jazzy documentation+1



## **3. 建立在线项目工作空间**

```
mkdir -p ~/ai_robotics_lab
cd ~/ai_robotics_lab

mkdir -p \
  ros2_ws/src \
  simulation/gazebo \
  simulation/isaac \
  ai/vision \
  ai/vla \
  ai/agent \
  datasets \
  deployment/docker \
  docs

cd ros2_ws
colcon build
```

这个目录以后可以同步到 GitHub，并在 The Construct、云 GPU 工作站和 Jetson 之间共享代码。

# **五、在线实验室的实际工作流程**

我建议采用三个独立的开发环境。

**环境 A：普通机器人开发**

免费为主

Windows → The Construct → ROS 2 → Gazebo → Foxglove

用途：ROS 2、移动机器人、导航、机械臂基础控制。

**环境 B：高级 AI 仿真**

按需使用 GPU

Windows → Brev → Ubuntu → Docker → Isaac Sim → Isaac Lab

用途：人形机器人、视觉、物理仿真、强化学习。

**环境 C：真实机器人训练**

混合开发

Windows → Hugging Face → LeRobot → SO-ARM101 → Jetson

用途：数据采集、模仿学习、VLA 训练、真实机器人部署。

**数据流设计：**

```
          GitHub Repository
                  |
        +---------+---------+
        |                   |
   Cloud ROS 2          Cloud GPU
        |                   |
     Gazebo              Isaac Sim
        |                   |
        +---------+---------+
                  |
             Robot Models
                  |
              LeRobot
                  |
            Trained Model
                  |
             Jetson AI
                  |
           Physical Robot
                  |
              Foxglove
```

这样，你开发的算法可以先在仿真中测试，再部署到真实机器人，最后通过 Foxglove 观察运行情况。

# **六、90 天在线 AI Robotics 实战计划**

我把计划分为 12 周，每周有明确的开发任务和交付成果。

| 周数     | 学习主题                    | 实战成果       |
| ------ | ----------------------- | ---------- |
| 第 1 周  | Linux / Python / Git    | 在线开发环境     |
| 第 2 周  | ROS 2 Node / Topic      | 发布订阅系统     |
| 第 3 周  | Service / Action / DDS  | 机器人通信系统    |
| 第 4 周  | URDF / Gazebo / TF2     | 虚拟移动机器人    |
| 第 5 周  | SLAM / LiDAR            | 2D 建图      |
| 第 6 周  | Nav2                    | 自主导航       |
| 第 7 周  | OpenCV / YOLO           | AI 视觉识别    |
| 第 8 周  | MuJoCo / Isaac Sim      | 机械臂仿真      |
| 第 9 周  | LeRobot / ACT           | 机械臂模仿学习    |
| 第 10 周 | SmolVLA / VLM           | 视觉语言动作     |
| 第 11 周 | LangGraph / Robot Agent | 自主任务规划     |
| 第 12 周 | Docker / Deployment     | 完整机器人 Demo |

## **七、必须完成的四个专业项目**

[ROS2与Navigation2入门教程-开始使用Nav2 - 爱折腾-创客智造实验室](https://images.openai.com/static-rsc-4/zYoHhCAPZ1Lm2ITXO9yuaOZUC5i2rTdfttNJxjlFdraTk6-FY3Z1Rf5X6c_yDks51jnwINIStswOtp7pfbzGcLXwBdvFo7RIjiQKDlQGiZjyqIYCFCwSg_DKkhJhHs4lmV5lj0DBmg2hhO-f5S__9bOmMZRJfZ7AK2s2Ji7K9zQ?purpose=inline)

**项目 1：Autonomous Mobile Robot**

Day 30–45

- ROS 2
- LiDAR
- SLAM
- Nav2
- Gazebo

成果：机器人能够自主建图和导航。

[LeRobot vs. Traditional Robotic Arms - Hackster.io](https://images.openai.com/static-rsc-4/Xzb71jkivQFB69lIp9gxAevzUM-jETxSNDMC-e0yjvJIwd8rLmlQchpjUMMhI9_aRX-lCBAaqfPsXeWYTCMgwtjYf8-7aVFWQ7KlVIFOhIuVnvx2fQ94E9pguH2leinVf-KFQS5JVZPmooD560nTjDld1mg1aTX76DtPhuz55yM?purpose=inline)

**项目 2：AI Robotic Arm**

Day 45–60

- SO-ARM101
- Forward / Inverse Kinematics
- LeRobot
- ACT

成果：机械臂通过示范学习抓取。

[Robot Learning in Simulation | Use Case | NVIDIA](https://images.openai.com/static-rsc-4/fq17JvzV22dOQuTQ-VSgvedlUqreM3byolvkN_-fYV2tPvBI-KXbo19hHf-VgE3T6CUUTPz6u7PKmKX-WLr5-kxcljnwZt015Y_yQl7gclD_iGJPbG9pOE1WAkU2bj4-bvwTF0U_W6rYFQLXgdSm8VTpHXiba-VEnBgDPHWQfLA?purpose=inline)

**项目 3：Humanoid Simulation**

Day 60–75

- MuJoCo
- Isaac Sim
- Isaac Lab
- Reinforcement Learning

成果：完成虚拟人形机器人关节控制和基础运动策略。

[RT-2: Vision-Language-Action Models](https://images.openai.com/static-rsc-4/I8GFnJd9AZ4QrlGiO3CAmC5ayCLXwCEYQfJtYV0mcofcC7NSKErTsSPDY9KMVMC4SN1HeW6usgGKkYMiEb5DZMFxvAJ86nCFoZpsIo2CFh4M2z5rIy5xvzN_AlqC18bQA-1YMgp3hkWKvQ52icQOPqgPSJjmmTBkTy52eboGGaw?purpose=inline)

**项目 4：AI Agent Robotics**

Day 75–90

- LLM
- VLM
- SmolVLA
- LangGraph
- ROS 2 Actions

成果：用户通过自然语言下达指令，机器人完成感知、规划和动作执行。

# **八、$1,500 在线实验室预算**

我建议把云端服务和真实机器人硬件结合起来，而不是把 $1,500 全部花在硬件上。

| 项目                     | 预算         |
| ---------------------- | ---------- |
| Jetson Orin Nano Super | $399       |
| SO-ARM101 机械臂          | $399       |
| 移动底盘 + LiDAR           | $175       |
| Camera + ESP32         | $50        |
| SSD、供电、接线配件            | $70        |
| The Construct 1个月      | $44 左右     |
| Isaac Sim 云 GPU（约40小时） | $72        |
| Hugging Face GPU Jobs  | $25        |
| 税费及价格浮动预留              | $150       |
| **总计**                 | **$1,384** |
| **剩余**                 | **$116**   |

以上为预算目标，不是供应商报价保证。GPU 按 Hugging Face L40S 公开参考价 $1.80/小时估算；SO-ARM101 请以实际套件配置和结账价为准。

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face+1



我的建议是分批采购：

- 第 1–30 天：只使用免费在线平台。
- 第 31–60 天：购买 Jetson 和机械臂。
- 第 61–90 天：按需要租云 GPU，完成 AI 训练和综合演示。

这样不会一开始就产生大量云计算费用。

# **九、最终应该建立的 GitHub 项目组合**

90 天结束时，我希望你的 GitHub 上有以下六个项目：

| GitHub 项目                 | 技术栈                   |
| ------------------------- | --------------------- |
| ros2-autonomous-robot     | ROS 2 / Gazebo        |
| ros2-slam-navigation      | SLAM / Nav2           |
| ai-robot-vision           | YOLO / OpenCV         |
| lerobot-manipulation      | LeRobot / ACT         |
| humanoid-isaac-simulation | Isaac Sim / Isaac Lab |
| langgraph-robot-agent     | LLM / VLM / ROS 2     |

这比单纯完成几十个在线课程更有价值。

# **十、现在开始：第一周具体操作**

建议按照以下顺序执行：

## **Week 1 — Online Lab Setup**

**第一周任务清单**

0/10 完成

注册 GitHub 账户

注册 The Construct 免费账户

注册 Hugging Face 账户

注册 NVIDIA Developer 账户

注册 Foxglove 账户

安装 Windows WSL2 + Ubuntu 22.04

安装 VS Code 和 Git

创建 personal-ai-robotics-lab 仓库

完成 ROS 2 Publisher / Subscriber 实验

在 Gazebo 中运行第一个机器人

&#x20;复制任务清单

## **我的最终技术路线**

# **Personal AI Robotics Lab 2027**

未来研发平台的目标架构

**Robotics**

ROS 2 / Nav2 / SLAM

**Simulation**

Gazebo / Isaac / MuJoCo

**AI / ML**

PyTorch / YOLO / VLA

**Agent**

LangGraph / LLM / VLM

## **Autonomous AI Robot**

Perception → Reasoning → Planning → Action → Learning↳

**我最看重的建议：** 先把 ROS 2 + Gazebo + LeRobot + Isaac Sim 四个平台打通。它们构成了从传统机器人开发到 AI 机器人学习的完整技术链。

等这套平台建立起来，你就有能力继续深入 Humanoid、VLA 和自主机器人 Agent，而不必每学习一种新技术就重新搭建环境。
