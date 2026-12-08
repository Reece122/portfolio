---
layout: project
title: AutoTurret
description: A camera-driven pan/tilt turret that tracks a moving target and holds a laser on it
technologies:
  - SolidWorks
  - FDM printing
  - Python
  - Jetson Orin Nano
  - YOLO11
featured: true
image: /assets/images/turret-rig.jpg
imagealt: 3D printed pan and tilt turret with a camera and laser next to a laptop
---

I designed and built this on my own: CAD, printing, wiring, vision, control and dashboard.

## Mechanical design

Six parametric PLA parts, refined over three print revisions. In version 2, I moved the axial load on the pan axis into a thrust bearing so none of it reaches the servo output shaft.

![SolidWorks isometric view of the turret assembly]({{ "/assets/images/turret-cad.jpg" | relative_url }})

## Controls

Proportional control left a permanent lag behind moving targets. Estimating target velocity in world space and adding velocity feedforward cut RMS error from 202 px to 20 px **in simulation** (not yet verified on hardware).

## Measured on hardware

- Custom YOLO11 drone detector trained on the Jetson: mAP@50 of 0.976
- Camera frame rate raised from 9.3 to 14.9 fps
- Mean loop latency of 6.40 ms over 201 samples

![Browser dashboard with live tuning sliders]({{ "/assets/images/turret-dashboard.jpg" | relative_url }})

[Source code](https://github.com/reece122/turret-dashboard)
