---
layout: project
title: Radiation Fault Detection
description: Test software and hardware for qualifying radiation shielding at Melagen Labs
technologies:
  - Python
  - C++
  - CUDA
  - Jetson Orin Nano
featured: true
image: /assets/images/melagen-beam.jpg
imagealt: Test hardware lined up in front of a proton beam nozzle
---

From July to August 2026, I built a fault detection stack for a fleet of eight Jetson boards used in proton beam testing, with five monitoring channels per board. I also cut shielding samples, helped build the test fixture and assembled the board cluster.

- Validated the detectors without a beam by injecting faults into GPU memory
- Recorded 28,800 current samples with zero sensor failures

![Plot of one hour of baseline current draw]({{ "/assets/images/melagen-current.jpg" | relative_url }})

[Test suite](https://github.com/Melagen-Labs/jetson-orin-see-testsuite)
