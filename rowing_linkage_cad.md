# Technical CAD Schematic - Rowing Linkage (ATM V0.2)

This document outlines the mechanical interface between the human operator and the Tri-Star drive cluster.

## 📐 Leverage Geometry
- **Lever Arm Length (L_lever):** 650mm (Optimized for 300% torque conversion).
- **Pivot Point:** Mounted to the main drive axle via silent sprag-clutch bearing.
- **Human Interface:** 25mm diameter ergonomic grip at the lever apex.

## ⚙️ Drive Assembly Logic

```mermaid
graph LR
    A["Rowing Lever (Grip)"] --> B["Lever Arm (650mm Alum)"]
    B --> C["Sprag-Clutch Bearing (HF2016)"]
    C --> D["Main Drive Axle (20mm Steel)"]
    D --> E["Tri-Star Cluster Center"]
    E --> F["Step Clearance Sequence"]
```

## 🛠️ Mechanical Interface Details

### 1. Sprag-Clutch Integration
- **Clutch Model:** HF2016 (20mm Internal Diameter / 16mm Width).
- **Housing:** Pressure-fitted into the CNC-machined aluminum pivot of the lever.
- **Keying:** The drive axle must be surface-hardened to HRC 58-62 to prevent the sprags from "digging" into the steel over time.

### 2. Reciprocating Motion
- **Power Stroke:** Rearward pull engages the clutch, rotating the axle.
- **Return Stroke:** Forward push allows the lever to freewheel silently while the vehicle maintains forward momentum.
- **Asynchronous Drive:** Left and right levers operate independently, allowing for precision tank-steering during climbs.

## 📏 Critical Clearances
- **Leg Sweep:** Levers are offset 15 degrees outward to ensure clear clearance for the operator's legs during high-repetition rowing.
- **Climb Path:** The lever travel arc does not intersect with the 20cm stair riser path when the front clusters are in the "stepping" phase.
