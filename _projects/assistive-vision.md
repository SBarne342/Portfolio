---
title: "Wearable Assistive Vision System"
summary: "Real-time object detection and multi-sensory haptic/bone-conduction guidance on AR glasses."
date_range: "Fall 2026"
featured: true
order: 1
tags: ["Computer Vision", "RT-DETR", "Embedded", "Python"]
hero_image: "/assets/images/assistive-vision-demo.gif"
github: "https://github.com/yourusername/assistive-vision"
demo: "https://youtube.com/..."
---

## Objective & Constraints
Design a low-latency, wearable spatial awareness system for visually impaired users using Rokid AR glasses and a wide-angle UVC camera, constrained by mobile thermal limits and sub-100ms end-to-end feedback latency.

## System Architecture
1. **Perception:** Wide-angle UVC capture routed to mobile inference running quantized **RF-DETR / RT-DETR** models.
2. **Spatial Mapping:** Bounding-box azimuth and relative proximity estimation.
3. **Feedback Loop:** Directional haptic pulses paired with spatialized bone-conduction audio cues.

## Key Engineering Trade-offs
* **Model Selection:** Benchmarked YOLOv8 vs. RT-DETR on mobile hardware; selected RT-DETR for superior small-obstacle recall without non-maximum suppression (NMS) latency spikes.
* **Calibration:** Applied wide-angle radial distortion correction ($k_1, k_2$) prior to azimuth projection to prevent peripheral distance errors.

## Validation & Results
* **Inference Speed:** Sustained 28 FPS on mobile compute.
* **User Testing:** Reduced obstacle collision rate by 65% across indoor navigation trials.
