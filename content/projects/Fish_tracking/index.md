---
title: "Weakly Electric Fish Tracking" 
date: 2025-11-30
projectGroup: research
tags: ["ROS2", "LED"]
author: ["Edzel"]
summary: "Integrating a full control pipeline using ROS2 for weakly electric fish studies." 
cover:
    image: "cover.png"
    alt: "E. virescens"
    relative: true
# editPost:
#     URL: "https://ieeexplore.ieee.org/document/10802301"
#     Text: "2024 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)"

---

---

##### Links

+ [1. General folder](https://drive.google.com/drive/folders/1teC4xdhko8D9nxMjjrb0WRNXQrJaYiFE?usp=sharing)
+ [2. Motor Chirp Signal](https://drive.google.com/file/d/1WwMxXNGLms1-NlTRk_BB0x0gxE8Yh1gn/view?usp=sharing)
+ [3. Motor Chirp figure](https://drive.google.com/file/d/1RUS8NR9Q4sjn4oGK3E4ixRC_DEo0NfYI/view?usp=sharing)
+ [4. Motor Tracking with video detection, unit test](https://drive.google.com/file/d/1jd55sCb7qezHUpr2iHpaKM1Qv6ZnMkfd/view?usp=sharing)
+ [5. DLC Training Evaluation (Tracking performance stats)](https://drive.google.com/drive/folders/1daZj7eo4LOlOLXGyiYHj1VpxbCjLsC7a?usp=sharing)


## Introduction

To investigate active sensing in weakly electric fish, we developed a closed-loop tracking rig. Since these fish naturally seek shelter, we move the cart(refuge) at variable gains relative to the fish's own movements. By manipulating these gains under varying lighting conditions and other settings, we can learn how the fish uses its electric sense to maintain its position.
![](diagram.png)
For now, conditions to change the light are under investigation so led are mostly running at constant brightness for now.

---

## III. Required hardware
All hardware has been and will be purchased through LIMBS.
Hardware in use:
1. PC (I9-9900K, 32G, 2080Ti, Ubuntu 24 LTS without RT kernel)
2. Stepnet STP-075-07 Motor Driver.
3. Intellidrive BEMA-M45 Stepper Motor, Encoder Set
4. PSU for Motor
5. Arduino UNO R4 (x3)
6. LED Stripe (WS2812B)
7. Camera (Genie NANO M1930-NIR)
8. Aluminum Rails 
9. Various connectors for different protocols
10. DC power supply (5V 15A)

---

<!-- ## IV. Quickstart
Links for demonstration videos will be post with corresponding launch file description. Experiments on real fish hasn't done yet, but the rig is ready for that. -->

<!-- ### 1. Build packages
ROS Jazzy and ubuntu 24 LTS is used for this project. This is a customized-hardware-heavy project. Because communication with arduino is involved, **"simulations" are hardware in loop**, if connection with arduino is not established, launch process will abort.

For most of the package build:
```bash
# please make sure rosdep is initialized and updated
$ cd Fish_ROS_PKG
# This should mainly install aravis package automatically, as camera driver.
$ rosdep install --from-paths src --ignore-src -y
# Suggest skip package requires learning environment first.
$ colcon build --packages-skip fish_dlc_tracking
```

> [**IMPORTANT!**] The current DLC pakcage manually links to the libraries in a preconfigured directory, direct using venv may cause python version conflict and path issue between ros2 and learning environment. So this part requires manual configuration.

**To build DLC package:** you need to create a venv that contains dependency in <code>Fish_ROS_PKG/src/fish/dlc_tracking/requirements.txt</code>, then make sure corresponding path in CMskeLists.txt are linked to the venv in your computer.

The pre-recorded video for DLC testing can be found [here](https://drive.google.com/file/d/1flyjy-sJb5HQy3ysJz5FG4FpOLQ2cY6m/view?usp=sharing). 


### 2. Launch files (with video link for demonstration)
> It is recommended to connect Arduino for motors first, so that ACM0 will be assigned to it, and Arduino for Led later. The project for now only contains codes but will have wiring diagrams in the future.

To launch full close loop tracking with pre recorded video:
(Prerecorded video was read frame by frame and published to the camera output topic to mimic real capture content), can switch to real camera connection by change config file <code>config/dlc_tracking.yaml</code>: [Full loop video](https://drive.google.com/drive/folders/1Jmp0U2mPEYeaR2Cq51unc0dzQr3SeSxX?usp=sharing)
```bash
$ ros2 launch fish_dlc_tracking full_system.launch.py
```

To launch main motor initialization only (ready for reciving CMDS from other nodes):
[Motor Initialization Video](https://drive.google.com/drive/folders/1teC4xdhko8D9nxMjjrb0WRNXQrJaYiFE?usp=sharing)
```bash
$ ros2 launch my_robot_bringup my_robot.launch.py
```
To launch main motor initialization with led and assign port for led:
```bash
# Note that everything related to port needs to be checked, otherwise may cause conflict
$ ros2 launch my_robot_bringup my_robot.launch.py led:=true port_name:=/dev/ttyACM1
```
To launch led control only [LED CLI control video, immediate and ramp](https://drive.google.com/file/d/1cjWNW79VfKUduOq6rYQ6LSFJ06caL1w4/view?usp=sharing):
```bash
# The default port for led is /dev/ttyACM0 if not specified
$ ros2 launch led_bringup led.launch.py led:=true port_name:=/dev/ttyACM0 
```-->

## IV. Deliverables
### V.(a) Minimum Deliverables (Completed)
Tracking: A package that is able to track the real fish position from images extracted from fish video or given signal.

hardware interface: Rework the hardware interface package and description to use the Arduino.

### V.(b) Expected Deliverables (Completed)
ROS2 Controller package that gets the DLC results, computes an error and sends commands to the arduino (through hardware inteface). 

### V.(c) Maximum Deliverables (Pending)
Simulation: Same as above + cleanup gazebo package and description. Check camera matches real one and consider using image of a mock fish (TODO see if a fish can be simulated).

## V. Timetable
* will be detailed if needed
  
| Week | Task | Status |
| :--- | :--- | :--- |
| 1-3| Initialization, Check dependency, Assign Roles | Complete |
| 4 | Test Motor & Camera, find/write suitable driver | Complete |
| 5-7 | Check & Test on LED spec, Motor control, DLC implementaion | 1st Edition complete |
| 8-11| Finalize LED spec & Node control, Complete whole implementaion | Complete |
| 11-12 | Revising Implementation | Complete |
|12-TBD| Initial end-to-end experiment, Bug Fixes & Improvement| To be adjusted |

## VI. Note

Unfortunately, code cannot be released due to copyrights.

<!-- ## VII. Team Members
1. Jiacheng Li 
2. Krishil Patel
3. Rohan Jay -->


---