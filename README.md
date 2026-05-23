# 🚀 ASCEND: Autonomous Surveyor Challenge for Exploration, Navigation, and Dynamics

> **Proposal Report by Aruna-Sanchar (10062)**  
> **Institution:** Narayana Engineering College, Nellore  
> **Date:** December 2025  

![ISRO Challenge](https://img.shields.io/badge/ISRO-Innovation%20Challenge-orange) ![Status](https://img.shields.io/badge/Status-Proposed-success)

---

## 📖 Overview

The **ASCEND** framework is designed to showcase self-directed aerial exploration in environments completely lacking GPS functionality, drawing inspiration from future planetary surface missions. 

It consists of a **micro-UAV (rotorcraft)** and a **solar-powered ground station**, operating fully autonomously without human intervention. The UAV can take flight, capture images, detect target features using local coordinates, and return for automated precision docking, data transfer, and charging.

## 🌟 Key Features & Novelty

Our proposal introduces several innovative, indigenous technical features tailored for extreme, GPS-denied environments:

- ☀️ **Solar-Powered Autonomous Mission Loop:** Self-sustaining 100W base station mirroring true planetary operations.
- 🧠 **Dual-Pi "Split Intelligence" Architecture:** Separates real-time flight navigation (UAV Pi 5) from heavy image validation (Base Station Pi 5) via RF data handshake.
- 🛩️ **Custom Indigenous H7 Flight Controller:** Built specifically for this challenge. Removes unnecessary GNSS ports to save weight while leveraging high-speed STM32H7 processing.
- 🛠️ **PETG-CF Monocoque Structure:** 3D-printed composite frame with integrated conductive docking terminals for seamless energy transfer.
- 👁️ **Hybrid Perception & Recovery (VIO):** Uses Visual-Inertial Odometry, Optical Flow, LiDAR, and a 5-second "Inertial-only Dead Reckoning" failsafe for robustness against visual dropouts.

---

## 🏗️ System Architecture

### UAV Sub-Systems
1. **Propulsion:** Quadcopter X-configuration with 4 brushless DC motors (2306 1750KV) and 5.1-inch tri-blade propellers.
2. **Compute & Navigation:** Raspberry Pi 5 coupled with an Arducam Global Shutter camera, TFmini Plus LiDAR, and dual IMUs.
3. **Power:** 6S (1300-1500mAh) high-discharge Li-Po battery.

### Base Station Sub-Systems
- **Compute Unit:** Raspberry Pi 5 for image database matching.
- **Docking & Power:** Conductive passive mechanical funnel linked to a 12V LiFePO4 buffer battery and solar controller.
- **Communication:** High-speed 2.4GHz/5.8GHz RF modules for telemetry and image handshake.

---

## ⚙️ Realization & Software Strategy

The UAV operates entirely via homegrown software based on **ROS 2**. 
It executes an OpenCV-based pipeline for object detection, ORB feature matching against a seed database, and RANSAC for geometric verification. A hierarchical failsafe system continuously monitors power, VIO drift, RF links, and structural integrity.

### Emergency Response 
- **Navigation Failure:** Automatically switches to dead-reckoning hovering.
- **Low Power:** Calculates "Point of No Return" and triggers Autonomous Return-to-Home (RTH).
- **Communication Loss / Hardware RF Kill Switch:** Immediately enters safe-land mode.

---

## 📊 Project Management & Timeline

**Total Estimated Cost:** ₹91,400 INR

**Core Modules:**
- Navigation & SLAM Algorithms
- Computer Vision & Feature Matching
- Ground Station Communication
- Indigenous Flight Control Software
- Mechanical Design & Sensor Integration

---
*Developed for the ISRO ASCEND Challenge.*
