# BeachBot AI – Smart Beach Cleaning Robot

> An autonomous AI-powered robot designed to improve beach cleaning efficiency, reduce manpower and operational costs, and combat coastal pollution.

[![Demo Video](https://img.shields.io/badge/YouTube-Demo%20Video-red?logo=youtube)](https://www.youtube.com/watch?v=ZWalqDr9FTI&t=43s)
[![Project Report](https://img.shields.io/badge/Report-PDF-blue?logo=adobeacrobatreader)](./docs/Beachbot.pdf)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Demo Video](#demo-video)
- [Problem & Solution](#problem--solution)
- [Hardware Prototype](#hardware-prototype)
- [System Architecture](#system-architecture)
- [Core Technologies](#core-technologies)
- [How It Works](#how-it-works)
- [Results](#results)
- [Project Report](#project-report)
- [My Contributions & Key Learnings](#my-contributions--key-learnings)
- [Achievements & Competitions](#achievements--competitions)
- [Repository Structure](#repository-structure)

---

## Project Overview

**BeachBot AI** is an autonomous beach cleaning robot developed for robotics and innovation competitions. It applies computer vision, LiDAR navigation, and embedded system design to address real-world coastal waste management challenges.

---

## Demo Video

Click the thumbnail below to watch BeachBot AI in action:

[![BeachBot AI Demo](./images/diagrams/video_page.png)](https://www.youtube.com/watch?v=ZWalqDr9FTI&t=43s)

---

## Problem & Solution

### Problem

Beach environments face several ongoing challenges:

- Large volumes of waste accumulation along coastlines
- High manpower and operational costs for manual cleaning
- Poor visitor experience and environmental harm due to pollution

### Solution

<p align="center">
  <img src="./images/diagrams/solution.png" alt="BeachBot AI Solution Overview" width="550" />
</p>

BeachBot AI provides an automated cleaning system featuring:

- **AI Garbage Detection** for identifying waste in real time
- **Autonomous Navigation** powered by LiDAR mapping and obstacle avoidance
- **Waste Collection & Classification** using onboard sorting mechanisms
- **Renewable Energy Support** for sustainable outdoor operation

---

## Hardware Prototype

| Chassis & Vision Head | Full Prototype with Collection Bins |
| :---: | :---: |
| <img src="./images/prototype/robot_chassis.jpeg" alt="BeachBot Chassis Prototype" width="320" /> | <img src="./images/prototype/robot_full.jpg" alt="BeachBot Full Prototype with Side Bins" width="320" /> |

---

## System Architecture

<p align="center">
  <img src="./images/diagrams/architecture.png" alt="Hardware System Architecture" width="550" />
</p>

The hardware architecture consists of:

- **Camera** for real-time object detection
- **LiDAR Sensor** for environmental mapping and obstacle avoidance
- **Control Board** for autonomous navigation and actuation
- **Garbage Collection Mechanism** for gathering and sorting waste

---

## Core Technologies

The project integrates AI and robotics technologies:

- **YOLO (You Only Look Once)** for real-time object detection
- **LiDAR** for SLAM/mapping and obstacle avoidance
- **Computer Vision** for waste identification
- **Embedded Systems** for robot control and sensor integration

| YOLO Object Detection | LiDAR Navigation |
| :---: | :---: |
| <img src="./images/diagrams/yolo.png" alt="YOLO Object Detection" width="260" /> | <img src="./images/diagrams/lidar.png" alt="LiDAR Navigation" width="260" /> |
| Processes camera input to detect and locate different types of garbage in real time during operation. | Scans the environment to build a map, follow planned paths, and avoid obstacles autonomously. |

---

## How It Works

<p align="center">
  <img src="./images/diagrams/work_flow.png" alt="BeachBot AI Workflow" width="700" />
</p>

1. **Detect** – Identify beach waste in real time using AI computer vision.
2. **Navigate** – Move autonomously across the beach while avoiding obstacles via LiDAR.
3. **Collect & Sort** – Gather and classify garbage into onboard storage bins.

---

## Results

- Reduced overall beach cleaning time
- Lowered manual labor requirements
- Decreased long-term operational costs

---

## Project Report

Read the full technical and business report here: [Beachbot.pdf](./docs/Beachbot.pdf)

---

## My Contributions & Key Learnings

### My Contributions

- Participated in system design and development
- Worked on hardware and software integration
- Assisted in testing and implementation
- Contributed to project presentations and competition pitches

### Key Learnings

- Applying AI and computer vision concepts to physical robotics
- Integrating hardware components with embedded software
- Engineering problem-solving for real-world environmental scenarios
- Team collaboration in multidisciplinary engineering projects

---

## Achievements & Competitions

| Date | Competition / Event | Award / Recognition |
| :--- | :--- | :--- |
| **April 2024** | **HKNETEA 6th Greater Bay Area STEAM Excellence Award 2024** | Silver Award |
| **June 17, 2024** | **VTC Carbon Neutrality Forum 2024** | Outstanding Sustainability Project Showcase |
| **June 2024** | **The 10th Hong Kong University Student Innovation & Entrepreneurship Competition** | Certificate of Award |
| **June 26, 2024** | **ITCC Innovation Awards 2024** | Certificate of Silver Award |
| **July 6, 2024** | **YDC Dare to Change Business Pitch Competition** | Certificate of Excellence |
| **July 2024** | **The 19th Cross-Strait, Hong Kong & Macao University Student Programming Competition** | Third Prize |
| **August 20, 2024** | **Yeung Kin Man Youth Industrial Incubation Programme – Industrial Project Competition** | 2nd Runner-up (Information Technology) & 1st Runner-up (Best Video Award) |

### Competition Highlights

| ITCC Innovation Awards 2024<br>*(Certificate of Silver Award)* | Yeung Kin Man Youth Industrial Incubation Programme<br>*(2nd Runner-up in IT & 1st Runner-up in Best Video)* |
| :---: | :---: |
| <img src="./images/achievements/competition1.jpeg" alt="ITCC Innovation Awards 2024" width="380" /> | <img src="./images/achievements/competition2.jpeg" alt="Yeung Kin Man Youth Industrial Incubation Programme" width="380" /> |

| YDC Dare to Change Business Pitch Competition<br>*(Certificate of Excellence)* | The 10th Hong Kong University Student Innovation & Entrepreneurship Competition<br>*(Certificate of Award)* |
| :---: | :---: |
| <img src="./images/achievements/competition3.jpeg" alt="YDC Dare to Change Business Pitch Competition" width="380" /> | <img src="./images/achievements/competition4.jpeg" alt="The 10th Hong Kong University Student Innovation & Entrepreneurship Competition" width="380" /> |

| IoT Data Hackathon 2024 |
| :---: |
| <img src="./images/achievements/competition5.jpeg" alt="IoT Data Hackathon 2024" width="420" /> |

---

## Repository Structure

```text
BeachBotAI/
├── README.md
├── .gitignore
├── docs/
│   └── Beachbot.pdf
└── images/
    ├── achievements/
    │   ├── competition1.jpeg
    │   ├── competition2.jpeg
    │   ├── competition3.jpeg
    │   ├── competition4.jpeg
    │   └── competition5.jpeg
    ├── diagrams/
    │   ├── architecture.png
    │   ├── lidar.png
    │   ├── solution.png
    │   ├── video_page.png
    │   ├── work_flow.png
    │   └── yolo.png
    └── prototype/
        ├── robot_chassis.jpeg
        └── robot_full.jpg
```
