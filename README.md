# VITA-1: Autonomous Medical & Home Healthcare Assistant Robot

**VITA-1** (*Vision & Intelligent Tele-Assistance*) is a 5-foot (`~145 cm`) autonomous home-healthcare assistant designed to help seniors and recovering patients stay safe, hydrated, and on schedule with their medications.

## Core Subsystems
1. **Autonomous LiDAR Navigation Base (`cad/base/`):** Low-center-of-gravity `45 cm × 45 cm` wheeled chassis driven by dual `12V` high-torque encoder motors, a `9-DOF` IMU, and a `360° RPLIDAR` running ROS2 SLAM for obstacle-free indoor navigation.
2. **Modular Care Spine & Locked Medication Trays (`cad/torso/`):** `120 cm` `2020` T-slot aluminum extrusion spine supporting two waist-height trays—a **servo-locked 4-compartment pill dispenser** (unlocks only after patient facial verification) and a non-slip **hydration/vitals tray**.
3. **Eye-Level Conversational AI Head (`cad/head/` & `software/`):** Mounted at `~145 cm` eye level on a `2-DOF` pan/tilt neck, combining a **Raspberry Pi 5**, **Camera Module 3**, **microphone/speakers**, and **dual IPS animated eyes** for facial recognition, scheduled voice reminders, and caregiver emergency alerts.
4. **Custom 4-Layer Power PCB & Auto-Charging Dock (`pcb/`):** Custom KiCad power-distribution and motor-control board powered by a safe `12V 10Ah LiFePO4` battery with spring-loaded rear contacts for autonomous wall docking.

## Preliminary Bill of Materials (BOM) — Tier 1 (`< $500 USD` Budget)

| Component | Qty | Supplier | Est. Cost (USD) | Subsystem |
| :--- | :---: | :--- | :---: | :--- |
| **Raspberry Pi 5 (4GB) + Active Cooler** | 1 | DigiKey / CanaKit | $68.00 | Main AI & ROS2 Navigation Brain |
| **Raspberry Pi Camera Module 3 (Wide)** | 1 | DigiKey / CanaKit | $35.00 | Facial Verification & Eye-Contact Tracking |
| **360° RPLIDAR A1M8 / C1 Laser Scanner** | 1 | RobotShop / Amazon | $65.00 | Real-Time Room Mapping & Obstacle Avoidance |
| **2× 12V High-Torque Geared Motors + Encoders + Wheels** | 1 | Amazon / RobotShop | $54.00 | Differential Drive Base Propulsion |
| **Dual-Channel Motor Driver + BNO085 9-DOF IMU** | 1 | Amazon / DigiKey | $28.00 | Closed-Loop Odometry & Heading Control |
| **12V 10Ah LiFePO4 Battery + Smart Charger** | 1 | Amazon | $55.00 | Safe Non-Flammable Medical Power Pack |
| **2020 T-Slot Aluminum Extrusion Kit + Corner Brackets** | 1 | Amazon | $42.00 | 5-Foot (`145 cm`) Modular Structural Spine |
| **3× Micro/Standard Servos (`Pan/Tilt Neck` + `Pill Lock`)** | 3 | Amazon | $21.00 | 2-DOF Head Motion & Secure Medication Latch |
| **USB/I2S Mic + Stereo Speakers + Dual IPS Eye Displays** | 1 | Amazon | $27.00 | Conversational Voice & Expressive Digital Eyes |
| **Custom KiCad Power/Motor PCB + 3D-Printed Shells** | 1 | JLCPCB | $60.00 | Custom Carrier Board, Head Shell & Pill Carousel |
| **Estimated Total** | — | — | **$455.00 USD** | **$45.00 USD buffer under $500 Tier 1 cap** |
