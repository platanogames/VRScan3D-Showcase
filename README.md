# VRScan3D

### Professional 3D Scanning Simulator for Technical Training

> Built on **Unreal Engine 5.5** | **7 Real Scanner Models** | **13 Export Formats** | Cloud via **PlayFab**

<!-- BADGES -->
![Unreal Engine 5.5](https://img.shields.io/badge/Unreal_Engine-5.5-0E1128?style=flat&logo=unrealengine)
![Commercial](https://img.shields.io/badge/License-Commercial-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)

---

## Overview

VRScan3D is a **professional-grade terrestrial laser scanning simulator** built for technical training and education. It faithfully replicates the complete workflow of real 3D scanning — from setting up the scanner in the field, configuring scan parameters, acquiring point clouds, to exporting industry-standard file formats.

Designed for **surveying courses**, **geomatics programs**, and **corporate training**, VRScan3D removes the barriers of expensive equipment and field logistics. Students and professionals can practice with accurate virtual replicas of scanners from **FARO**, **Leica**, and **Trimble** — learning the same interfaces and workflows they'll encounter on the job.

**Why VRScan3D?**
- Real scanner specifications — not generic approximations
- Industry-standard export formats (E57, LAS, PLY, PTX...)
- Physics-based sensor behavior including noise, beam divergence, and angular errors
- Photorealistic environments powered by Lumen and Nanite
- Cloud-based progress tracking for structured training programs

---

## Key Features

### Realistic Scanner Simulation
- Operate virtual scanners with **authentic controls and interfaces** matching real hardware
- **Real-time point cloud preview** — watch the scan build progressively, just like in the field
- Physics-based scanning with accurate **beam behavior**, **range limitations**, and **field of view**
- Configurable scan resolution and quality settings per scanner model

### 7 Professional Scanner Models
Every scanner in VRScan3D uses **manufacturer-published specifications** for range, speed, accuracy, field of view, and beam characteristics. This means students learn the real capabilities and limitations of each instrument.

| Scanner | Manufacturer | Max Range | Scan Speed | Field of View | Range Accuracy |
|---------|-------------|-----------|------------|---------------|----------------|
| **FARO Focus X330** | FARO | 330m | 976,000 pts/sec | 360° x 300° | ±2mm |
| **Leica BLK360** | Leica | 60m | 360,000 pts/sec | 360° x 300° | ±4mm @ 10m |
| **Leica BLK360 G2** | Leica | 75m | 680,000 pts/sec | 360° x 300° | ±3mm @ 10m |
| **Leica RTC360** | Leica | 130m | 2,000,000 pts/sec | 360° x 300° | ±1.9mm + 10ppm |
| **Trimble TX6** | Trimble | 120m | 500,000 pts/sec | 360° x 317° | ±2.5mm @ 30m |
| **Trimble X9** | Trimble | 300m | 2,170,000 pts/sec | 360° x 300° | ±1.5mm + 5ppm |
| **Generic TLS** | — | 300m | 500,000 pts/sec | 360° x 150° | ±3mm |

### Point Cloud Processing
- **Realistic noise simulation** — point clouds include distance-dependent noise matching each scanner's accuracy specification
- **Configurable quality levels** — from fast preview scans to ultra-high-density captures
- **Real-time filtering** — deduplication, outlier removal, and smoothing
- Process millions of points without interrupting the simulation

### Multi-Format Export
Export your scans in **13 industry-standard formats**, compatible with all major point cloud processing software:

| Format | Type | Compatible With |
|--------|------|----------------|
| **E57** | LiDAR industry standard | CloudCompare, Cyclone, ReCap, SCENE |
| **LAS / LAZ** | ASPRS standard (+ compressed) | CloudCompare, LAStools, QGIS, ArcGIS |
| **PTX** | Leica exchange format | Cyclone, CloudCompare |
| **PLY** | Stanford polygon format | MeshLab, CloudCompare, Blender |
| **PTS** | Leica point format | Cyclone, CloudCompare |
| **XYZ** | Simple coordinate format | Any text editor, most software |
| **CSV** | Spreadsheet compatible | Excel, Python, MATLAB |
| **JSON** | Structured data | Custom workflows, web applications |
| **XML** | Tagged data | Enterprise systems |
| **TXT** | Custom template | Any application |
| **Binary** | Compressed binary | High-performance pipelines |

### Import & Convert
Import existing point clouds (LAS, LAZ, E57, PTX, PLY, PTS, XYZ, CSV, JSON) for visualization, re-processing, or format conversion.

### Motion Scanning
- **Handheld scanner simulation** — scan while moving through the environment
- **Trajectory tracking** and visualization
- Continuous point acquisition with real-time accumulation
- Ideal for teaching mobile mapping concepts

### Cloud Integration
- **User authentication** with secure login and registration
- **Cloud saves** for scan projects and session progress
- **Analytics dashboard** for training metrics
- **Auto-login** with encrypted local tokens
- Powered by **PlayFab** (Microsoft Azure)

### Training & Assessment
- **Guided tutorials** for beginners — step-by-step scanning workflows
- **Free practice mode** — open exploration with full scanner access
- **Quality scoring** based on scan coverage, density, and efficiency
- **Progress tracking** across sessions and courses
- **Exportable reports** for instructors and training managers

---

## Supported Scanners — Detailed Specifications

### FARO Focus X330
Premium long-range scanner for large-scale surveying. Class 1 eye-safe laser (1550nm). Exceptional range with high accuracy. Known for outdoor and industrial applications.

### Leica BLK360 (Gen1)
Compact, affordable entry-level scanner. Lightweight design ideal for indoor applications. 830nm wavelength with 360° x 300° coverage.

### Leica BLK360 G2
Second generation with improved range (75m vs 60m), better accuracy (±3mm vs ±4mm), and faster scan speed. Same compact form factor.

### Leica RTC360
High-performance mid-range scanner. 2 million points per second with ±1.9mm accuracy. Features VIS (Visual Inertial System) for automated registration. Industry benchmark for BIM/AEC workflows.

### Trimble TX6
Rugged, reliable scanner designed for demanding environments. 360° x 317° field of view (widest vertical coverage). Self-leveling with IP54 dust/water protection rating.

### Trimble X9
Flagship scanner with exceptional specifications. 300m range, 2.17M pts/sec, ±1.5mm accuracy, 0.20 mrad beam divergence. Top-tier performance for all applications.

See [docs/scanners.md](docs/scanners.md) for complete specification comparison.

---

## Screenshots

<!-- Replace these placeholders with actual screenshots -->

| View | Description |
|------|-------------|
| ![Scanner Setup](docs/screenshots/placeholder-setup.png) | *Scanner placement and configuration in a photorealistic environment* |
| ![Scanning](docs/screenshots/placeholder-scanning.png) | *Real-time point cloud acquisition with progressive visualization* |
| ![Point Cloud](docs/screenshots/placeholder-pointcloud.png) | *Completed point cloud with millions of colored points* |
| ![Export](docs/screenshots/placeholder-export.png) | *Multi-format export interface with quality presets* |
| ![HUD](docs/screenshots/placeholder-hud.png) | *Scanner HUD showing real-time scan statistics* |

> **Note:** Screenshots will be added as the application approaches release. The images above are placeholders.

---

## Technical Stack

| Component | Technology |
|-----------|------------|
| **Engine** | Unreal Engine 5.5 |
| **Language** | C++ / Blueprints |
| **Backend** | PlayFab (Microsoft Azure) |
| **Rendering** | Lumen (Global Illumination) + Nanite (Geometry) |
| **Point Clouds** | Real-time rendering with millions of points |
| **Platform** | Windows 10/11 (primary) |
| **Input** | Mouse + Keyboard, Gamepad |

---

## Target Audience

| Profile | Use Case |
|---------|----------|
| **Training Centers** | Equipment-free scanning certification courses |
| **Universities** | Geomatics, surveying, and civil engineering programs |
| **Survey Companies** | Employee onboarding and equipment familiarization |
| **Students** | Self-paced learning without field access |
| **Instructors** | Structured assessment with progress tracking |
| **Equipment Vendors** | Product demonstrations and training material |

---

## Access & Licensing

VRScan3D is a **commercial product** currently in active development.

### Platano Games

**Website:** [www.platanogames.es](https://www.platanogames.es)

For **demo access**, **institutional licenses**, or **partnership inquiries**, contact us through the website.

---

## Also by Platano Games

### [PGX Framework](https://github.com/platanogames/PGX-Framework)
Professional modular framework for Unreal Engine 5 — 23 plugins, 11 production-ready systems, star topology architecture.

### [Lyra Architectural Study](https://github.com/platanogames/Lyra-Architectural-Study)
Complete architectural dissection of Epic's LyraStarterGame — 668 C++ files commented, 29 textbook chapters.

### [Docs Converter](https://github.com/platanogames/docsconverter)
Open-source Markdown to HTML/PDF/DOCX/EPUB converter.

---

## License

VRScan3D is proprietary software.

**Copyright (c) 2025-2026 Platano Games. All rights reserved.**

This repository is a public showcase only. The source code is not included.

---

<p align="center">
  <strong><a href="https://www.platanogames.es">www.platanogames.es</a></strong><br>
  <em>Professional game development tools and education</em>
</p>

---

## Version en Espanol

VRScan3D es un **simulador profesional de escaneo 3D terrestre** desarrollado en Unreal Engine 5.5, orientado a la formacion tecnica y educacion profesional.

### Que es VRScan3D?

Un simulador que replica fielmente el flujo completo de trabajo de los escaneres laser 3D terrestres: desde la configuracion del equipo en campo, pasando por la adquisicion de nubes de puntos, hasta la exportacion en formatos estandar de la industria.

### Funcionalidades principales

- **7 modelos de scanner reales** (FARO, Leica, Trimble) con especificaciones del fabricante
- **Simulacion fisica realista** — ruido, divergencia de haz, errores angulares y de rango
- **13 formatos de exportacion** — E57, LAS/LAZ, PTX, PLY, PTS, XYZ, CSV, JSON, XML, TXT, Binary
- **Importacion** de nubes de puntos existentes (9 formatos)
- **Escaneo en movimiento** — simulacion de scanner handheld con tracking de trayectoria
- **Entornos fotorrealistas** con Lumen y Nanite
- **Integracion cloud** con PlayFab para gestion de usuarios y progreso
- **Sistema de evaluacion** — tutoriales guiados, practica libre, puntuacion por calidad
- **Informes exportables** para instructores

### Scanners incluidos

| Scanner | Rango | Velocidad | Precision |
|---------|-------|-----------|-----------|
| FARO Focus X330 | 330m | 976K pts/s | ±2mm |
| Leica BLK360 | 60m | 360K pts/s | ±4mm |
| Leica BLK360 G2 | 75m | 680K pts/s | ±3mm |
| Leica RTC360 | 130m | 2M pts/s | ±1.9mm |
| Trimble TX6 | 120m | 500K pts/s | ±2.5mm |
| Trimble X9 | 300m | 2.17M pts/s | ±1.5mm |

### Acceso

Producto comercial en desarrollo activo. Para demos, licencias institucionales o colaboraciones: [www.platanogames.es](https://www.platanogames.es)
