<div align="center">

# OCR-Based PLC Project

### A compact Raspberry Pi camera station for reading text, with a touchscreen interface

**Phan Van Hoang Anh**<br><sub>Engineering internship, Milwaukee Vietnam · Test Lab · 2024</sub>

<p>
<img src="https://img.shields.io/badge/Raspberry%20Pi-5-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi: 5">
<img src="https://img.shields.io/badge/Task-OCR-2C5364?style=flat-square" alt="Task: OCR">
<img src="https://img.shields.io/badge/Status-hardware%20overview-lightgrey?style=flat-square" alt="Status: hardware overview">
</p>

</div>

---

<p align="center"><img src="assets/ocr_device_front.jpg" width="78%" alt="Front view: touchscreen interface with a live view area and Start and Done buttons"></p>

## TL;DR

A self-contained vision station for optical character recognition (OCR). The camera looks down at the target, a Raspberry Pi 5 does the computing, and the operator works from the screen on top.

> [!NOTE]
> This repository currently documents the hardware prototype only. The source code is not published here.

## Hardware

<p align="center"><img src="assets/ocr_device_back.jpg" width="70%" alt="Rear view: Raspberry Pi 5 with active cooler, camera module and lens on a red mounting plate"></p>

| Component | Part |
|---|---|
| Compute | Raspberry Pi 5 with active cooler |
| Camera | Raspberry Pi camera module with interchangeable lens, connected by a flat ribbon cable |
| Lens | 16 mm, f/1.4, 10 MP, with manual focus and aperture |
| Display | Touchscreen mounted on the back of the Raspberry Pi |
| Frame | Red mounting plate that holds the camera facing down and the screen tilted toward the operator |

## Operator interface

| Element | Purpose |
|---|---|
| Image area | Space for the camera view |
| **Start** / **Done** | Begin and finish a session |
| Address line | Shows the device's network address, hidden in the photo above |

---

<div align="center"><sub>Maintained by <a href="https://github.com/hoanganhidi0822">Phan Van Hoang Anh</a> · Questions and bug reports are welcome in Issues.</sub></div>
