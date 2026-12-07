<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:76B900&height=190&section=header&text=Venkatesh%20Vishal%20Patil&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20%26%20Robotics%20%C2%B7%20Simulation%20%C2%B7%20Embedded%20Systems&descSize=16&descAlignY=58" alt="header"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=76B900&center=true&vCenter=true&width=620&lines=M.Sc.+AI+%26+Robotics+%40+Hochschule+Hof+%F0%9F%8E%93;Building+robots+in+NVIDIA+Isaac+Sim+%F0%9F%A4%96;ROS+2+%C2%B7+Nav2+%C2%B7+Computer+Vision;Hardware-in-the-loop+with+ESP32+%E2%9A%A1;Open+to+Werkstudent+roles+in+Germany" alt="typing intro"/>
</p>

<p align="center">
  <a href="mailto:venkateshpatil124@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=Vvp999&style=for-the-badge&color=76B900&label=Profile+views" alt="profile views"/>
</p>

---

## 👋 About me

- 🎓 **M.Sc. Artificial Intelligence & Robotics** at Hochschule Hof, Germany
- 🤖 I build robots in **simulation** and connect them to **real hardware**: Isaac Sim, ROS 2, ESP32
- 🔭 Currently working on **sim-to-real**: CAD-to-robot pipelines, synthetic data for YOLO, robot picking in Isaac Sim
- 💼 **Open to Werkstudent / internship roles** in robotics, simulation and computer vision
- 📍 Bavaria, Germany

---

## 🚀 Featured projects

<table>
<tr>
<td width="55%" valign="top">

### [CAD-to-Robot](https://github.com/Vvp999/cad2robot)
**From a CAD file to a robot pick, without manual labelling.** Synthetic images rendered in **Isaac Sim** train a **YOLO11** detector that finds a real 3D-printed part, and a simulated **Franka** arm picks it.

- 🎯 **19 / 19** real photos found, **0** false detections, trained only on synthetic data
- 🦾 Live sim cell (camera → detector → Franka pick): **96 / 100** parts picked, 24 ms per detection
- 🔍 Each detector version fixed a shortcut the model had learned, found by testing on real photos
- 🛣️ Next: physics conveyor, ROS 2 and a real robot arm

<p>
  <img src="https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLO11-00FFFF?style=flat-square&logoColor=black"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
</p>

</td>
<td width="45%" align="center">
  <a href="https://github.com/Vvp999/cad2robot">
    <img src="https://raw.githubusercontent.com/Vvp999/cad2robot/main/docs/sim_pick.gif" width="300" alt="Franka arm picking the CAD V-block in Isaac Sim"/>
  </a>
</td>
</tr>
<tr>
<td width="55%" valign="top">

### [ESP32 × ROS 2 × NVIDIA Isaac Sim](https://github.com/Vvp999/esp32-isaac-sim-teleop)
**Hardware-in-the-loop robot teleoperation.** A physical joystick on an ESP32 drives a simulated Jetbot in **Isaac Sim 6.2** over **ROS 2 Jazzy**, while an LCD "robot face" reacts to how you drive.

- ⚡ ESP32 firmware (C++): calibrated 50 Hz sampling + custom serial protocol
- 🐍 Python `rclpy` bridge → `/cmd_vel` with fail-safe stop
- 🧩 Isaac Sim OmniGraph: ROS 2 subscriber → differential controller → wheel joints

<p>
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
</p>

</td>
<td width="45%" align="center">
  <a href="https://github.com/Vvp999/esp32-isaac-sim-teleop">
    <img src="https://raw.githubusercontent.com/Vvp999/esp32-isaac-sim-teleop/main/media/demo.gif" width="260" alt="ESP32 joystick driving a robot in Isaac Sim"/>
  </a>
</td>
</tr>
</table>

---

## 🤖 More projects

| Project | What it does | Tech |
|---|---|---|
| 🏠 **[Smart Room Assistant Robot](https://github.com/Vvp999/smart-room-assistant-yolo)** | Voice-controlled TurtleBot3: says a room → Nav2 drives there → YOLO11 scans for objects (mAP50 0.94) | ROS 2 · Nav2 · SLAM · Gazebo · YOLO11 |
| ✈️ **[AI Travel Planner](https://github.com/Vvp999/AI-Travel-Planner)** | LLM agent that plans German train trips with live weather, Deutsche Bahn timetables and a budget check | Python · Claude API · tool calling |
| 🚁 **Drone-based precision agriculture** (Bachelor thesis) | Quadcopter with a CNN that detects crop diseases (93.5%) and GPS-tags them | Python · TensorFlow · OpenCV |

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=ros,python,cpp,opencv,pytorch,tensorflow,arduino,linux,ubuntu,git,github,matlab,vscode&perline=7" alt="skills"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NVIDIA%20Isaac%20Sim-76B900?style=for-the-badge&logo=nvidia&logoColor=white"/>
  <img src="https://img.shields.io/badge/Omniverse%20%2F%20USD-1A1A1A?style=for-the-badge&logo=nvidia&logoColor=76B900"/>
  <img src="https://img.shields.io/badge/Gazebo-F58113?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Nav2-22314E?style=for-the-badge&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLO-00FFFF?style=for-the-badge&logoColor=black"/>
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
</p>

---

## 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Vvp999&show_icons=true&theme=github_dark&hide_border=true&title_color=76B900&icon_color=76B900" alt="stats"/>
  <img height="165" src="https://streak-stats.demolab.com?user=Vvp999&theme=github-dark-blue&hide_border=true&ring=76B900&fire=76B900&currStreakLabel=76B900" alt="streak"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Vvp999&theme=github-compact&hide_border=true&color=76B900&line=76B900&point=ffffff" alt="activity graph"/>
</p>

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&pause=1500&color=8B949E&center=true&vCenter=true&width=500&lines=Thanks+for+visiting!+Let's+build+robots+together+%F0%9F%A4%96" alt="outro"/>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:76B900,100:0d1117&height=110&section=footer" alt="footer"/>
</p>
