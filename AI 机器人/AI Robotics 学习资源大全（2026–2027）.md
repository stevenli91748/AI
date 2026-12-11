# **AI Robotics 学习资源大全（2026–2027）**

结合你要建设的在线 AI Robotics Lab，我建议不要把机器人学习理解成单纯学习 ROS 2 或 NVIDIA Jetson。

真正的 AI Robotics Engineer 需要掌握六个领域：

1. Robotics Engineering：机器人基础理论
2. ROS 2：机器人软件系统
3. Computer Vision：机器视觉
4. Robot Simulation：机器人仿真
5. AI / VLA：机器人智能与动作学习
6. Humanoid Robotics：人形机器人

下面按**官方课程、免费学习网站、在线实验室、书籍、实战项目**整理。

# **一、最值得学习的 12 个网站**

建议收藏

## **第一组：机器人基础与 ROS 2**

[Open Source First — The Anomalous Company](https://images.openai.com/static-rsc-4/f2CodnzRzIXR9AvvpQzqKXuesQ-8ZUdY7dLFliQvv9WFlznxP8dP4NsOFRhY_pSxayRVp4JysB7YV7hFrLskXBv_eHBjna23x4FMqmjDR9L-fUmiimpHvKrjJ9UjZodhHeqr50TU57giV32yUAiEtnK7dfZn66kE3eDHJ8O6WsY?purpose=inline)

**1. ROS 2**

必须学习

- ROS 2 Node
- Topic / Service / Action
- DDS
- TF2
- URDF / Xacro
- Launch System

费用：免费开源

[ROS 2 Humble 官方文档](https://docs.ros.org/en/humble/?utm_source=chatgpt.com) · [ROS 2 Jazzy 官方文档](https://docs.ros.org/en/jazzy/?utm_source=chatgpt.com)

[ROS 2 Jazzy Jalisco Released! - ROS General - Open Robotics Discourse](https://images.openai.com/static-rsc-4/r0hQ-fTYirDVJtEP3xeaDNC7bKJ7smg924mm5Wdfi7Uu0Q0O1CNy5VyoJ4LJk-KRmHyLnKL43GflIukI9NESSoiK1viFQ5swTcOno9cRtdkcWVbRm-N0biG_wTLHtX5GyAGgZJTgZ1vPZmBJpTu4zE1Z__NiRokjprKp17gzcMU?purpose=inline)

**2. Gazebo**

- 机器人物理仿真
- 摄像头和 LiDAR 模拟
- 机器人运动控制
- ROS 2 集成

费用：免费

[官方学习教程](https://gazebosim.org/docs/?utm_source=chatgpt.com)

[ROS2로 turtlebot3 제어하기 3장. Nav2 이해하기와 파이썬 환경설정](https://images.openai.com/static-rsc-4/FO0nbCGXsJ5w08lccnCwpIQl3Qzld6z9wYSN5wKIeoQOg3AmfyrsGF6Ni7U4WyDbTeAhlpLlyBYnLDbwRMXmrvPxF5BRFygebn0MK5z7MWHnfRWm3eY0mFblANri-geMd1ST7ac7rkGn7qp52sMY_RD6GtalVpJy78d_TPNKaV0?purpose=inline)

**3. Nav2**

- SLAM
- 路径规划
- 自主导航
- 避障

费用：免费

[Nav2 官方教程](https://docs.nav2.org/?utm_source=chatgpt.com)

[ROS2：rm_moveit2_config功能包说明 | 睿尔曼智能科技](https://images.openai.com/static-rsc-4/NiOL8agp9iRDoFI8k0mvaOyNB0W3D8DrrVeeNo8kQjw7eoDxT4wlTcgPV9aEgSPyfXS68JQBXBBigmYm85dPGehZJoyXbOKQpLpi98uZSUNzX9SSSN_242eTmu8d5oqRXodVA1mRxdXhnYH6ICCUm0LIjiDW3t3Lcd0xzSfRa9M?purpose=inline)

**4. MoveIt 2**

- 机械臂运动学
- 轨迹规划
- 碰撞检测
- Pick and Place

费用：免费开源

[MoveIt 2 官方教程](https://moveit.picknik.ai/main/index.html?utm_source=chatgpt.com)

## **第二组：NVIDIA AI Robotics**

[Isaac Sim – 机器人仿真和合成数据生成 | NVIDIA 开发者](https://images.openai.com/static-rsc-4/4uSAMCFDBoKdLNNlb46Y6RnKYhQeBhyEBX7CtEpap_DQ-UPSWHsrGwBPn0rDW2zUbSbNqZr-lNgh4lY8CWOwSNa9CNsHVC3iEbq7TzvGLGnZDe8yFmRkOYPX-tHtkcpfmmCsIVD0X1BqNrE4ugq1eltn-2LAUfSXGVhKqrXB5fo?purpose=inline)

**5. NVIDIA Isaac Sim**

重点学习

- 3D 机器人仿真
- 物理模拟
- 合成数据
- ROS 2 Bridge
- 数字孪生

软件免费使用，硬件或云 GPU 可能收费。

[官方文档](https://docs.isaacsim.omniverse.nvidia.com/latest/?utm_source=chatgpt.com) · [免费入门课程](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-sim/latest/index.html?utm_source=chatgpt.com)

[How Isaac Lab Accelerates Reinforcement Learning — Getting Started With Isaac Lab](https://images.openai.com/static-rsc-4/j6tK4tr8jTQl94WKXoZGdCFo15PR7_OB2SdH_PN0XxGzgZYytu1hNpWabwWOTxNKfcdbxKMJG8LmXooP44LRfX6Tlf6BhfVN3kUPyiJTS7tsos_JsXWcQmfaUxSL4uPJbhvY-NF7YvL0kSYZEjO3MmCEbgxo7fjYYLfWDrOU6oI?purpose=inline)

**6. NVIDIA Isaac Lab**

- Reinforcement Learning
- Imitation Learning
- Humanoid Control
- Robot Policy Training

费用：框架免费开源，GPU 资源另计

[官方教程](https://isaac-sim.github.io/IsaacLab/?utm_source=chatgpt.com) · [NVIDIA 学习入口](https://developer.nvidia.com/isaac/lab?utm_source=chatgpt.com)

[Jetson Isaac ROS Visual SLAM Tutorial](https://images.openai.com/static-rsc-4/trROLxBQPiVYkHcBwW0O_pJ1K16Y6jAT_MnTOGL5EHY6p-oQfi2eAJHJflLdzgHrFxEiMgzyxFepJGIPewQkBV2WPFW418nFIlBVtHYncqCM8_rcfKR6HSTfawFpyBfzDd22-VXBlpHy3pjBHTRwGm5OFoIF-RpWeZKAljtn5Ag?purpose=inline)

**7. NVIDIA Isaac ROS**

- Visual SLAM
- AI Perception
- 3D Mapping
- Jetson 部署

费用：免费开源软件

[官方教程](https://developer.nvidia.com/isaac/ros?utm_source=chatgpt.com)

NVIDIA 已经提供完整的 Physical AI 免费自学课程，包括 Isaac Sim、Isaac Lab、Isaac ROS，以及 SO-101 机械臂的仿真到真实部署流程。建议把它作为你的高级学习主线。

[image](https://www.google.com/s2/favicons?domain=https://docs.nvidia.com\&sz=32)

Physical AI Learning+2



## **第三组：AI、VLA 和机器人学习**

[What Is Imitation Learning? - Hackster.io](https://images.openai.com/static-rsc-4/QrZV4ZYb5k7YPRNSt_K4WstLwBdmoQFqjK3vsDZQhtj7d0ODEjRh8WL-k2Iz0JkSgBkkzgRsAKd6-26atR3qnd23W3mqmNNXArq58i_3Q4NhG3WQwFJ6G_b7sN2wfpWFV21r1HzOFUC_bFgnV0G4Bkyydu9J2fqjKaLJCsGJb3M?purpose=inline)

**8. Hugging Face LeRobot**

重点学习

- SO-101
- ACT
- SmolVLA
- Robot Dataset
- Imitation Learning

费用：框架免费，云 GPU 可付费

[官方教程](https://huggingface.co/docs/lerobot?utm_source=chatgpt.com) · [GitHub](https://github.com/huggingface/lerobot?utm_source=chatgpt.com)

[Humanoid - Gymnasium Documentation](https://images.openai.com/static-rsc-4/rHroNa8gGuSwLizGdMHwqbvSt-kCXvaV3metB6ALil19iHrNJjO2qZ0Qmr4E3GfKV9lg11yC_Tof_OmRL-uf97q9bylwhzHvROEWrNmFObZv7MIJQGZ91u0hOC0s1S79VteuVZPqNfDaC4KHBscLw_OGyoPH5UozVmnJbSb-8lA?purpose=inline)

**9. MuJoCo**

- Humanoid
- Robot Dynamics
- Reinforcement Learning
- Motion Control

费用：免费开源

[官方网站](https://mujoco.org/?utm_source=chatgpt.com) · [GitHub](https://github.com/google-deepmind/mujoco?utm_source=chatgpt.com)

[OpenCV: YOLO DNNs](https://images.openai.com/static-rsc-4/Vs4E0Qcl94D0Emynli_H2jJGQ3o99svGGG_AhyOx1LwieMu0RovHiM3w37QL7Ro-hSqvir5Ro9n2Pg88b2mMPW4A6ztqTyv8O3v7Cb3vSFtVbJgN6gtp3919d8qPuYGUdpkGdLICFJpDD1piKMfZ9vHs7qwcDknifoOUV2pjgAg?purpose=inline)

**10. OpenCV**

- Image Processing
- Object Detection
- Camera Calibration
- Depth Vision

费用：免费开源

[官方教程](https://docs.opencv.org/?utm_source=chatgpt.com)

[Computer Vision in Robotics | Discover Ultralytics' AI solutions](https://images.openai.com/static-rsc-4/Q6hO1oUc3p3l3Fao94kEvyVP6tRvfx0wszpskhAZegkXWikIzsw4g63LPBzm5zG-iVVKTnGfmFhM4u7RTDeeSNIzoc2K7ZqTL60hCw_cUOyYWTVpGwlkeDxG0eXjgOAHxELaucnvOZ4qalb8Vq7E9R4rXSTIPsT1-UeH9xzTfgM?purpose=inline)

**11. Ultralytics YOLO**

- Object Detection
- Segmentation
- Tracking
- Pose Estimation

费用：开源使用有许可条件，商业用途需核对授权。

[官方教程](https://docs.ultralytics.com/?utm_source=chatgpt.com)

[Cómo Construir Agentes Autónomos IA con LangGraph: Tutorial Completo 2025 | BCloud Consulting](https://images.openai.com/static-rsc-4/n26FmpfsuA3bIXHGclAYWSnemkud7iFhz_wxBuICXBRXBP9bThjqKU7Swh_FDr_g9jvDU457e2evK_eMIHJvd1kp5mCAKxckCYraprDT48QOPfT0T54ToBxngklLR8AgiLqIfTxCERg6tlkDEc6lTGlGcz01uzpGhaUCH7PNbpQ?purpose=inline)

**12. LangGraph**

- Robot Agent
- Task Planning
- Tool Calling
- Multi-step Workflow

费用：开源框架免费，模型 API 可能收费

[官方教程](https://docs.langchain.com/oss/python/langgraph/overview?utm_source=chatgpt.com)

# **二、大学级机器人课程（强烈推荐）**

如果想达到专业工程师水平，建议补充大学课程，不要只看 YouTube。

| 课程                      | 学习内容                    | 费用        |
| ----------------------- | ----------------------- | --------- |
| MIT OpenCourseWare      | Robotics、控制、AI          | 免费        |
| Stanford Online         | Robotics、机器学习           | 部分免费      |
| Coursera                | Robotics Specialization | 旁听或付费     |
| Northwestern University | Modern Robotics         | 免费教材与课程资源 |

推荐资源：

- [MIT OpenCourseWare](https://ocw.mit.edu/?utm_source=chatgpt.com)
- [Stanford Online](https://online.stanford.edu/?utm_source=chatgpt.com)
- [Coursera Robotics Specialization](https://www.coursera.org/specializations/robotics?utm_source=chatgpt.com)
- [Modern Robotics 官方课程](https://modernrobotics.northwestern.edu/?utm_source=chatgpt.com)

特别推荐 Modern Robotics，它能帮助你理解机械臂、机器人运动学、动力学和轨迹规划。

# **三、机器人必读书籍**

[现代机器人学(机构规划与控制) 机器人学译丛书 人工智能参考书 可作为高年级机器人工程专业本科专业教材或研究生教材正版书籍_虎窝淘](https://images.openai.com/static-rsc-4/QPX11SBftvt9emMOeXCvI0AZBF8lywJgoJZ2dCbIU2rGRKycfQrVYYjlGV2_W9iC3gfSrXL6PrGo5tkkg6FTFHSiv6eFedhx213_v4dbKzZ9fxN0JG1zDzMkkW9Df2xgZcH2PJ9TwM1-HooEIHQxwrae_MV_Gjicgl9fFGplE28?purpose=inline)

**1. Modern Robotics**

优先购买或免费阅读

- Robot Kinematics
- Dynamics
- Motion Planning
- Control

[免费配套课程](https://modernrobotics.northwestern.edu/?utm_source=chatgpt.com)

[Probabilistic Robotics by Sebastian Thrun - Penguin Books Australia](https://images.openai.com/static-rsc-4/Pfm2RKcW2T4E8Us9gMSgT_1pnKxH2NUtEPUir13jc1-4YkXMEDD6rQChG4wzs-boHsckCZbFXd5vp607nzzpvowJd5NmvTuQHk-9MkC2cW8EFShrS_SCbYQwyHNVSClZuz31YLs5HKFqIDUP2_w6lKKW-8gD9DWrKUYp1eCZ8Xc?purpose=inline)

**2. Probabilistic Robotics**

- Localization
- SLAM
- Bayesian Filtering
- Robot Mapping

适合移动机器人和自主导航。

[Robotics: Modelling, Planning and Control | Springer Nature Link](https://images.openai.com/static-rsc-4/b45nUuP3iNZF2YLOaLNDeGveXSdDWutw4kSBMp3Y9c30Zsgjg3hZkHFg_UclEjDHjnu-WeqqSxInoFbireh8fhXpOOWKxiFfEjje99OtvW9o7mt_Q09vQ_jM46EaYLKRaYI58XrQ-PYNFh6ewa_S8pGP6SNqIE-u9bqHNoabTdw?purpose=inline)

**3. Robotics: Modelling, Planning and Control**

- 机器人建模
- 运动控制
- 轨迹规划
- 机械臂系统

[Deep Learning Book By Ian Goodfellow,yoshua Bengio,aaron Courville, ('tc') | Indigo](https://images.openai.com/static-rsc-4/--xhr34f9Kyae9BJ6FwjEO_dD9r6BBAI2_PE28McyRzTAel1N1ZG2aEnIRfQdnBvZG3_uMcz8zWF3aBhNTlnG9R20u2cbcgBFSBIQQt9hdckwy-4i6_wqINgBUc5nsMVa7QXvA4zM2MZ57KOBKn0RilsJVbDrjg1-Xl3XAsF9BA?purpose=inline)

**4. Deep Learning**

- Neural Networks
- CNN
- Optimization
- Deep Learning Fundamentals

[免费在线阅读](https://www.deeplearningbook.org/?utm_source=chatgpt.com)

# **四、机器人学习顺序：从基础到高级**

这是我建议的完整学习路线。不要一开始就跳到人形机器人或 VLA。

# **AI Robotics Engineer Roadmap**

1. **Level 1：Programming & Mathematics**

   第 1–2 周
   - Python / C++
   - Linear Algebra
   - Calculus
   - Linear Algebra for Robotics
   - Linux / Ubuntu

   验收：用 Python 实现机器人坐标变换。
2. **Level 2：ROS 2 Engineering**

   第 3–4 周
   - ROS 2 Node
   - Topic / Service / Action
   - DDS
   - TF2
   - URDF

   验收：创建自己的 ROS 2 Robot。
3. **Level 3：Robot Simulation**

   第 5–6 周
   - Gazebo
   - MuJoCo
   - RViz2
   - Sensor Simulation
   - Robot Dynamics

   验收：虚拟机器人运动和传感器模拟。
4. **Level 4：Computer Vision & Navigation**

   第 7–8 周
   - OpenCV
   - YOLO
   - SLAM
   - Nav2
   - LiDAR

   验收：机器人自主导航和物体识别。
5. **Level 5：AI Robot Learning**

   第 9–10 周
   - PyTorch
   - LeRobot
   - ACT
   - SmolVLA
   - Imitation Learning

   验收：机械臂学习抓取动作。
6. **Level 6：Advanced Physical AI**

   第 11–12 周
   - Isaac Sim
   - Isaac Lab
   - Reinforcement Learning
   - VLA
   - Humanoid Robotics

   验收：完成仿真训练和机器人部署 Demo。

# **五、必须完成的 6 个实战项目**

学习机器人，项目比单纯看视频更重要。

[【ROS2 Jazzy】TurtleBot3をシミュレーションしてみた（エラー解決あり） | スマホゲームと漫画を生成AI(ChatGPT,claude,Gemini)で作成する](https://images.openai.com/static-rsc-4/o-HiZ7t3PKTtk_o6Eg59RUoI9AoVcDVLUhrH3CWYPtCz3hRYD5UKW9-4LM6iU1YkHUzJDej8f2i5T8zFsYidI-842ltrGGENJMMoF3NahsdHSTbzE6zFknWT2WlA5CFVqBR4XTWmr7u9oU4lZYYS9b3hFU5PH3Fp-rbFr_DiwsI?purpose=inline)

**Project 1：Autonomous Mobile Robot**

- ROS 2
- Gazebo
- LiDAR
- SLAM / Nav2

目标：机器人自主建图和导航。

[혼재된 환경에서의 효율적 로봇 파지를 위한 3차원 물체 인식 알고리즘 개발](https://images.openai.com/static-rsc-4/PeBf07gw8EOWXAww3lPagpB9zbiE-lERSrR54-xtEFeVN1P0SvzRtgKclNoejHPJ5_qGKwlL1WqvqUWThm3U5ma271H9ZNVCuvZ1bVnHz7fsaHJqQuZ6BI5QzN4NYT-QUwFX6Pt2Fbb9danToU6p6ZP-8ISLcCFHaCiPOTLugws?purpose=inline)

**Project 2：AI Vision Robot**

- OpenCV
- YOLO
- Jetson
- Camera

目标：识别、跟踪、定位目标物体。

[LeRobot vs. Traditional Robotic Arms - Hackster.io](https://images.openai.com/static-rsc-4/Xzb71jkivQFB69lIp9gxAevzUM-jETxSNDMC-e0yjvJIwd8rLmlQchpjUMMhI9_aRX-lCBAaqfPsXeWYTCMgwtjYf8-7aVFWQ7KlVIFOhIuVnvx2fQ94E9pguH2leinVf-KFQS5JVZPmooD560nTjDld1mg1aTX76DtPhuz55yM?purpose=inline)

**Project 3：AI Robotic Arm**

- SO-ARM101
- LeRobot
- ACT
- MoveIt 2

目标：机械臂自主抓取和放置。

[Environments — Isaac Lab Documentation](https://images.openai.com/static-rsc-4/fGHXucvcsiq8i_aZFaeg4bVT49hUC7HOgBRKB0tedPOhXCQl7qv9djDpAMYV0eYJ9Y77dKeDtzH0yjON-DRJJtZx2sJ8JlCcirJW9Z9lbU4gbKS-hdXuQwTK4XeVqQQv0c3ogv07F-YBCPwDza9n2Qkso-A1eblZ6gwvkTtQ_Qc?purpose=inline)

**Project 4：Humanoid Simulation**

- Isaac Sim
- Isaac Lab
- MuJoCo
- Reinforcement Learning

目标：人形机器人关节控制和运动策略。

[Vision–Language–Action Models: What Actually Matters for Generalist Robots | by Amjad Y Majid | Medium](https://images.openai.com/static-rsc-4/qmIE3hjPC0OfdtdBDTqQGWHv5ubnMnT-dsMB3WGOSuNI_u0kHfishL9d5g8CM1jNPkZs_8AoQVz8Vv1XJwoYQ2u2pC-LUbjbEJDc51A3W4UwrDlT3pnN3BOZ7oTDCj-_979e6KUt5R2eSzyg_vMSZbCrG2nQmNOs_ax-lfKY8PA?purpose=inline)

**Project 5：Vision Language Action Robot**

- VLM
- SmolVLA
- LeRobot
- PyTorch

目标：通过语言和图像控制机械臂。

[DLR showcases robotics highlights at automatica 2025 | P&T Review](https://images.openai.com/static-rsc-4/OOksux8MBKnBIEJfKMr3opFJjn7NdqmYobh572T0yPtpgqK7CierXPrqmu6ma7Pf09rwWpCKhChP7p0celUFfdFtydoWBSAPh2LIQszLV2NRRl4Pj0sB7lHjZFy-elB2oyE9kO3FFIDqlJWUSNFJVNtSGQJ_t2ql1Ov5e4AD64g?purpose=inline)

**Project 6：Autonomous AI Agent Robot**

- LangGraph
- LLM API
- ROS 2
- VLM

目标：理解指令、规划任务、调用机器人执行。

# **六、我最推荐的免费学习组合**

如果不想购买很多课程，先用下面这 8 个资源就足够启动：

| 顺序 | 资源                          | 费用     |
| -- | --------------------------- | ------ |
| 1  | ROS 2 官方教程                  | 免费     |
| 2  | The Construct 免费内容          | 免费起步   |
| 3  | Gazebo                      | 免费     |
| 4  | Modern Robotics             | 免费教材资源 |
| 5  | OpenCV                      | 免费     |
| 6  | NVIDIA Physical AI Learning | 免费课程   |
| 7  | Hugging Face LeRobot        | 免费     |
| 8  | MuJoCo                      | 免费     |

NVIDIA 现在还提供 SO-101 从数据采集、GR00T 策略训练到 Isaac Lab 仿真评估和真实硬件部署的课程，这与你计划购买的机械臂高度相关。

[image](https://www.google.com/s2/favicons?domain=https://docs.nvidia.com\&sz=32)

Physical AI Learning+1



# **七、现在开始你的第一阶段学习**

我建议不要一次性学习全部 12 个平台。

先从 ROS 2 和机器人仿真开始。

## **制定你的机器人学习计划**

**1. 你想先从哪个方向开始？**

ROS 2 + Gazebo（机器人基础）

NVIDIA Isaac Sim + Isaac Lab

AI + VLA + LeRobot

Humanoid 人形机器人

全部方向，系统学习

**2. 每周可以学习多少小时？**

5 小时

10 小时

15 小时

20 小时以上

**3. 学习资料语言**

中文讲解为主

英文官方资料为主

中英文对照

生成我的学习计划

**我的建议：** 你的目标应该是从 Java/Python 软件开发能力，逐步扩展到 ROS 2、机器人感知、运动控制和 VLA。最终形成一个能独立开发 AI Robot 的完整工程能力，而不只是会使用机器人仿真软件。
