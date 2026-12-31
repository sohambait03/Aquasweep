# AquaSweep 🌊
### ESP32-Based Remote-Controlled Water Surface Cleaning Robot

<p align="center">
  <strong>An Embedded Systems and Robotics Engineering Project</strong>
</p>

---

## 01. Project Overview
<p align="center">
  <img src="images/Aquasweep Overview.jpeg"
       alt="AquaSweep water surface cleaning robot project overview"
       width="750">
</p>

<p align="center">
  <em>Figure 1: AquaSweep project overview.</em>
</p>

AquaSweep is a remote-controlled robotic platform designed to support the collection of floating waste from water surfaces.

The system uses an ESP32 microcontroller as its central controller and a local Wi-Fi-based web dashboard for remote operation. It integrates motor control, GPS functionality and camera-based visual monitoring into a single robotic platform.

The project explores the application of embedded systems, wireless communication and robotics to environmental cleaning challenges.

## 02. Project Objectives

- Develop a robotic platform for water-surface cleaning.
- Implement remote operation through a local Wi-Fi web interface.
- Integrate an ESP32-based control architecture.
- Interface motor control electronics with the robotic platform.
- Incorporate GPS functionality and camera-based monitoring.
- Explore practical applications of robotics in environmental management.

## 03. Hardware Components

| Component | Function |
|---|---|
| ESP32 | Main microcontroller |
| GPS Module | Location information |
| Camera | Visual monitoring |
| L298N Motor Driver | DC motor control |
| DC Motors | Robotic movement |

## 04. Software and Technologies

- ESP32 Programming
- Embedded C/C++
- Local Wi-Fi Communication
- Web-Based Remote Control
- Arduino IDE (if used for firmware development)

## 05. System Architecture

The ESP32 acts as the central controller of AquaSweep.

The operator interacts with the robot through a locally hosted Wi-Fi web dashboard. Control commands are transmitted to the ESP32, which manages the connected motor driver and robotic movement.

GPS and camera functionality provide additional system capabilities.

## AquaSweep_Physical_Electrical_Wiring_Diagram

The system architecture of AquaSweep illustrates the integration of its major subsystems, including power management, sensing, processing and control, propulsion, waste collection, and wireless monitoring.

<p align="center">
  <img
    src="images/AquaSweep_Physical_Electrical_Wiring_Diagram.gif"
    alt="Animated system architecture of AquaSweep"
    width="850"
  />
</p>


## 06. Operating Principle

1. The operator connects to the robot's local Wi-Fi network.
2. The web dashboard is accessed through a browser.
3. The operator sends movement commands using the dashboard.
4. The ESP32 processes the received commands.
5. The motor driver controls the connected DC motors.
6. GPS and camera functionality support location information and visual monitoring.

## 07. Key Features

- ESP32-based embedded control.
- Local Wi-Fi remote operation.
- Browser-based control dashboard.
- DC motor control through L298N.
- GPS integration.
- Camera integration.

## 08. Engineering Areas

- Embedded Systems
- Robotics and Control Systems
- Wireless Communication
- Hardware Integration
- Environmental Engineering Applications

## 09. Future Improvements

- Autonomous navigation and waypoint tracking.
- Obstacle detection and avoidance.
- Automated floating-waste detection.
- Improved power management.
- Enhanced wireless communication and monitoring.

## 10. Project Status

Completed academic engineering project.

---

**Developed as an engineering project exploring the integration of embedded electronics, robotics and remote-control systems for water-surface cleaning applications.**
