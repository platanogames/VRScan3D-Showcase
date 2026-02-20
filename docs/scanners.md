# Supported Scanners — VRScan3D

VRScan3D simulates 7 professional terrestrial laser scanners with manufacturer-accurate specifications. Each scanner behaves according to its real-world capabilities, including range, speed, field of view, accuracy, and beam characteristics.

---

## Scanner Comparison

| Specification | FARO X330 | BLK360 | BLK360 G2 | RTC360 | TX6 | X9 | Generic |
|--------------|-----------|---------|-----------|--------|-----|-----|---------|
| **Manufacturer** | FARO | Leica | Leica | Leica | Trimble | Trimble | — |
| **Max Range** | 330m | 60m | 75m | 130m | 120m | 300m | 300m |
| **Scan Speed** | 976K pts/s | 360K pts/s | 680K pts/s | 2M pts/s | 500K pts/s | 2.17M pts/s | 500K pts/s |
| **FOV (H x V)** | 360° x 300° | 360° x 300° | 360° x 300° | 360° x 300° | 360° x 317° | 360° x 300° | 360° x 150° |
| **Range Accuracy** | ±2mm | ±4mm @ 10m | ±3mm @ 10m | ±1.9mm + 10ppm | ±2.5mm @ 30m | ±1.5mm + 5ppm | ±3mm |
| **Beam Divergence** | 0.19 mrad | 0.40 mrad | 0.35 mrad | 0.25 mrad | 0.30 mrad | 0.20 mrad | 0.50 mrad |
| **Wavelength** | 1550nm | 830nm | 830nm | 1550nm | 1500nm | 1550nm | 905nm |
| **Laser Class** | Class 1 | Class 1 | Class 1 | Class 1 | Class 1 | Class 1 | Class 1 |
| **Min Range** | 0.6m | 0.3m | 0.3m | 0.5m | 0.6m | 0.4m | 0.5m |

---

## FARO Focus X330

**Category:** Premium long-range scanner

The FARO Focus X330 is a high-performance terrestrial laser scanner designed for long-range scanning applications. With a maximum range of 330 meters and a Class 1 eye-safe laser at 1550nm, it's the workhorse of large-scale surveying, construction documentation, and forensic investigation.

**Key strengths:**
- Exceptional range (330m) for outdoor and large-volume scanning
- Very tight beam divergence (0.19 mrad) for high point density at distance
- ±2mm range accuracy
- Eye-safe 1550nm infrared laser
- Widely used in BIM, AEC, and forensic applications

**Typical applications:** Construction sites, building facades, infrastructure inspection, accident reconstruction, heritage documentation.

---

## Leica BLK360 (Gen1)

**Category:** Compact entry-level scanner

The Leica BLK360 revolutionized the market as one of the smallest and most affordable terrestrial laser scanners. At just 1kg and the size of a water bottle, it made 3D scanning accessible to a much wider audience.

**Key strengths:**
- Ultra-compact and lightweight design
- Simple one-button operation
- 360° x 300° coverage
- Integrated HDR camera for colored point clouds
- Affordable entry point to professional scanning

**Typical applications:** Interior scanning, BIM documentation, small-to-medium rooms, architecture.

**Limitations:** 60m range limits outdoor use; ±4mm accuracy is lower than premium models.

---

## Leica BLK360 G2

**Category:** Enhanced compact scanner

The second generation improves on the original BLK360 with extended range (75m vs 60m), better accuracy (±3mm vs ±4mm), and faster scan speed. It retains the same compact form factor while delivering notably improved performance.

**Key improvements over Gen1:**
- 25% more range (75m vs 60m)
- 25% better accuracy (±3mm vs ±4mm)
- ~89% faster scanning (680K vs 360K pts/sec)
- Improved beam quality (0.35 mrad vs 0.40 mrad)

**Typical applications:** Same as BLK360 but with better outdoor capability and higher precision requirements.

---

## Leica RTC360

**Category:** High-performance mid-range scanner

The Leica RTC360 is the industry benchmark for BIM/AEC professionals. With 2 million points per second and ±1.9mm accuracy, it delivers exceptional data quality. Its VIS (Visual Inertial System) enables automated scan registration in the field.

**Key strengths:**
- 2M pts/sec — one of the fastest scanners available
- ±1.9mm + 10ppm accuracy (top-tier precision)
- Excellent beam quality (0.25 mrad)
- 1550nm eye-safe laser
- VIS for automatic registration (not simulated in VRScan3D)
- Industry standard for AEC/BIM workflows

**Typical applications:** Building documentation, facility management, as-built verification, renovation planning.

---

## Trimble TX6

**Category:** Rugged field scanner

The Trimble TX6 is built for demanding environments. Its standout feature is the widest vertical field of view (317°) of any scanner in VRScan3D, plus IP54 dust and water protection. It's the go-to choice for harsh industrial environments.

**Key strengths:**
- Widest vertical FOV (317°) — captures more of the scene per scan
- IP54 rated — dust and splash protection
- Self-leveling for quick setup
- Robust construction for field conditions
- ±2.5mm accuracy at 30m

**Typical applications:** Industrial plants, mines, tunnels, outdoor infrastructure, harsh environments.

---

## Trimble X9

**Category:** Flagship premium scanner

The Trimble X9 represents the top tier of terrestrial laser scanning technology. With 300m range, 2.17 million points per second, and ±1.5mm accuracy, it delivers the best specifications across nearly every category.

**Key strengths:**
- Exceptional range (300m) rivaling the FARO X330
- Fastest scan speed (2.17M pts/sec) of any scanner in VRScan3D
- Best accuracy (±1.5mm + 5ppm)
- Tightest beam divergence (0.20 mrad) for supreme detail at distance
- 1550nm Class 1 eye-safe laser

**Typical applications:** Survey-grade documentation, large infrastructure, precision engineering, heritage sites, any application requiring maximum data quality.

---

## Generic TLS

**Category:** Training reference scanner

A generic terrestrial laser scanner profile designed as a balanced starting point for training. It doesn't represent a specific real-world model but provides reasonable specifications for learning scanning fundamentals.

**Key characteristics:**
- 300m range with 500K pts/sec speed
- 150° vertical FOV (narrower than real scanners)
- ±3mm accuracy
- Good default for learning without brand-specific behaviors

---

## Choosing the Right Scanner

| Need | Recommended Scanner |
|------|-------------------|
| Maximum range | FARO X330 or Trimble X9 |
| Best accuracy | Trimble X9 |
| Fastest scanning | Trimble X9 |
| Most compact | Leica BLK360 / BLK360 G2 |
| Best value | Leica BLK360 G2 |
| Harsh environments | Trimble TX6 |
| BIM/AEC standard | Leica RTC360 |
| Learning fundamentals | Generic TLS |

---

*All specifications are based on publicly available manufacturer datasheets. VRScan3D simulates these specifications for educational purposes. Always refer to official manufacturer documentation for real-world purchasing decisions.*
