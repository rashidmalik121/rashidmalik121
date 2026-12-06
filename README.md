<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Muhammad Rashid Mehmood — Computer Engineering, space systems and embedded AI. BSc Computer Engineering (AI), Abu Dhabi University, 2027.">
</p>

<p align="center">
  Computer engineering student building across <b>hardware, embedded systems, control, robotics and AI software</b>.<br>
  <b>Looking for a 16-week graduation internship.</b>
</p>

<p align="center">
  <a href="mailto:rashidmehmoodmalik202@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/rashid-malik-14510a351">LinkedIn</a> ·
  <a href="https://github.com/rashidmalik121">GitHub</a>
</p>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img src="assets/divider-dark.svg" width="100%" alt="">
</picture>

## About

I'm a final-year BSc Computer Engineering student (AI concentration) at Abu Dhabi University, graduating in 2027.
I like systems where the hardware, the firmware and the software all have to work together. My projects include a CubeSat-style
sensor payload, a camera-guided robot car, a level-control loop and a grounded AI assistant for patients.
I'm most at home at the boundary between electronics and code: wiring and testing sensors, writing the code that reads them, and building
the tools that make the data useful.

The projects below separate **team results** from **my own contribution**, and they say what was tested on real hardware, what was only simulated and what was never built.

## Engineering domains

<p align="center">
  <img src="assets/systems-map.svg" width="100%" alt="Systems map. Six featured projects plotted against six engineering layers. Helios Shield: core in hardware and embedded, supporting in control and software. Lane-Assist robot: core in hardware, embedded, control and vision, supporting in software. Tank level control: core in control, supporting in software. CareLoop: core in software, supporting in AI. Threat detection: core in vision, supporting in software. WebGPU review: core in research, supporting in software.">
</p>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img src="assets/divider-dark.svg" width="100%" alt="">
</picture>

## Featured projects

<img src="assets/projects/helios-header.svg" width="100%" alt="Project 01, space systems and embedded: Helios Shield. SatForge UAE 2026, team of 4, ESP32, bench prototype, not flown.">

A team project for SatForge UAE 2026: a 1U-format sensor payload. It streams UV level, magnetic-field change and temperature to a live ground dashboard. MPU6050 motion readings are logged locally to microSD and are not sent to the dashboard.
It is a **bench prototype**. It has not flown and has not been tested in a space environment.

- **Bench-verified:** ESP32 reading a UVM-30A UV sensor, a GY-273 magnetometer, an MPU6050 IMU and a DHT11 over I²C and ADC; logging to microSD as JSONL and CSV; an HTTPS POST to a Vercel endpoint every 2 s, which returns HTTP 200 and echoes the packet sequence number; the live web dashboard; a 3D-printed 3-part 10 cm frame.
- **Simulated only:** a wired two-board serial link in Tinkercad, an RC sensor filter in Multisim (f<sub>c</sub> ≈ 159 Hz), and a boost converter feeding an LM1117 power model (3.297 V into 33 Ω).
- **Not yet built:** the LoRa radio link, a working battery and solar power system, a calibrated UV index, and mass and envelope testing.
- **My role:** system architecture, electrical design and hardware integration, the Tinkercad and the Multisim models. The team's code is in a teammate's repository.

[Live dashboard](https://helioshield-iota.vercel.app/) · [Team repository](https://github.com/inshal8717/HeliosShield_by_FalconEye)

<img src="assets/projects/helios-evidence.jpg" width="100%" alt="Three photos. HS-1: the Helios Shield bench model with ESP32 and sensors next to its live data feed. HS-2: the ground dashboard in live mode showing sensor charts. HS-3: the 3D-printed 1U frame.">

<br>

<img src="assets/projects/lane-assist-header.svg" width="100%" alt="Project 02, robotics and autonomy: Lane-Assist robot car. AIRE475, February 2026, team of 3, OpenCV, YOLOv8n with ONNX.">

A course project (AIRE475, team of 3): a Raspberry Pi 4 car that follows a taped lane with an onboard camera and stops for obstacles detected by a neural network.

- **How it works:** HSV V-channel adaptive thresholding inside a region of interest finds the lane. A PD steering loop drives the differential-drive motors through an L298N. YOLOv8n, exported to ONNX and run with OpenCV DNN at 320 px on every third frame, detects people and vehicles and triggers a stop.
- **Measured in the report:** about 5 cm lateral deviation on a 20 cm lane (requirement ±10 cm), an average stopping distance of about 15 cm (requirement ≥ 10 cm), over 90 % correct obstacle decisions, at about 0.3 m/s. Total build cost was about AED 600.
- **My contribution:** I co-led the project with the other two members. Together with the team I worked on the system design, hardware assembly and core code implementation (shared tasks in the project plan). I personally owned PID steering tuning and the safety and reliability work.

<img src="assets/projects/lane-assist-evidence.jpg" width="100%" alt="Three photos. LA-1: the robot car with Raspberry Pi 4 and L298N motor driver. LA-2: the car following a taped lane during a test run. LA-3: the onboard camera's view of the lane.">

<br>

<img src="assets/projects/tank-header.svg" width="100%" alt="Project 03, control systems: single-tank level control. EEN365, 2026, team of 3, MATLAB, Simulink.">

A course project (EEN365, team of 3). The team modelled a nonlinear single-tank system in MATLAB/Simulink and compared open-loop, P, PI and PID control with actuator saturation (0–80 V) and anti-windup.

- **Steady-state error:** 98.42 % uncontrolled, 47.93 % with P, about 0 % with PI and PID. The tuned PID (K<sub>p</sub> 67.9, K<sub>i</sub> 0.56, K<sub>d</sub> 10.68) overshoots by 0.35 %.
- **Anti-windup:** cut average actuator power by about 4 % (1007.3 W to 965.3 W). It did not improve settling time.
- **Team:** Nurul Karim Absar, Muhammad Rashid Mehmood, Inshal Ahmed Syed.

[Demo video](https://youtu.be/4mm9V-ddnJc)

<img src="assets/projects/tank-evidence.jpg" width="100%" alt="Two plots. TC-1: tank level step responses for the uncontrolled, P, PI and PID cases. TC-2: the PID controller tracking a multi-step level reference.">

<br>

<img src="assets/projects/careloop-header.svg" width="100%" alt="Project 04, AI software and accessibility: CareLoop. GatewayHacks 2026, team project, React, FastAPI, Gemini.">

A team hackathon project (GatewayHacks 2026). CareLoop turns a clinician's discharge document into a structured care timeline and lets the patient ask questions about it.
The Copilot answers only from the patient's own records and refuses to give medical judgement.

- **My contribution (from the commit history, pushed from my second account, RashidMalik456):** the patient Copilot backend. Deterministic grounding over a closed set of intents picks whitelisted evidence. An LLM synthesis step sees only that evidence. A validation step requires citation IDs and rejects unsafe medical claims. I also wrote 5 test files with 63 tests, and most of the React front end: the timeline, the Copilot page and the accessibility styling.
- **Teammate's contribution:** project scaffolding, the document-extraction pipeline, the documents, check-ins and episodes APIs, the schemas and the product spec.

[Repository](https://github.com/mustufah101-cmyk/CareLoop)

<img src="assets/projects/careloop-architecture.svg" width="100%" alt="CareLoop architecture. Top row: clinician document, then a Gemini extractor, then a FastAPI and SQLite care-episode store, then the patient timeline UI. Bottom row: patient question, then deterministic grounding, then evidence-only LLM synthesis, then a validated answer with required citations. The timeline UI and the whole bottom row are marked as my implementation.">

### Also built

- **05 · Threat detection (CEN454, Group 21).** A YOLO-based knife and weapon detector. I annotated and verified about 653 knife images, reviewed label quality and tested the final model. The team trained the model. A known failure mode is screwdrivers being classified as knives. [Demo video](https://youtu.be/4KIayDuz2OQ)
- **CaseGuard (UGREEN Hackathon 2026, team of 3).** An AI Skill concept for UGREEN's AI NAS. It gathers the documents for an immigration case, extracts the key information and flags missing or incomplete evidence before submission. It is meant as a readiness check, not legal advice. We submitted a proposal and an initial Skill package in the first round. The team was not selected for the next stage.
- **GreenBytes / Duroob (Tatweer Hackathon 2026, team).**
- **Earlier coursework.** An 8-bit CPU in VHDL, an AI signature-authentication pen, and a smart-parking system with licence-plate recognition.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img src="assets/divider-dark.svg" width="100%" alt="">
</picture>

## Technical stack

**Hardware & embedded:** ESP32 · Raspberry Pi 4 · Arduino · I²C / SPI / ADC sensors · L298N motor drive · Tinkercad · Multisim<br>
**Control & modelling:** MATLAB · Simulink · PID design with saturation and anti-windup<br>
**Vision & AI:** OpenCV · YOLOv8 (Ultralytics) · ONNX · PyTorch · LLM grounding and validation<br>
**Software:** Python · C / C++ · JavaScript · React · FastAPI · SQLite · Java · VHDL · Git

**Certifications:** OpenCV Bootcamp (100 %), VLM Bootcamp (96 %) and Python for Beginners (100 %), all from OpenCV University, Dec 2025 · Cisco CCNA: Introduction to Networks, Dec 2025

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/orbit-link.svg">
  <img src="assets/orbit-link.gif" width="100%" alt="Animation: a small satellite circles Earth on an inclined orbit and sends cyan signal pulses down to a ground station while it is in view.">
</picture>

## Education & research

**Abu Dhabi University:** BSc Computer Engineering, AI concentration. Expected graduation 2027.

**06 · WebGPU for client-side and hybrid computing: a systematic review**<br>
Muhammad Rashid Mehmood, Ismail Abu Baker Elhassan, Sheikh Khubaib. Supervised by Prof. Mohammed Ghazal.<br>
A review of 52 peer-reviewed papers (2011–2025) comparing WebGPU with WebGL and looking at where computation runs: on the client, on the server or split between them.
It found that 48 % of studies ran on the client side, that 71 % involved compute or mixed workloads, and that publications peaked in 2024–25. The paper was entered in URIC 2026.

## Competitions & hackathons

These are participation entries. I'm not claiming any award, placement or finalist selection.

- **Engineering challenge:** SatForge UAE 2026, with Helios Shield
- **Research competition:** URIC 2026, with the WebGPU systematic review
- **Hackathons:** GatewayHacks 2026 (CareLoop) · UGREEN Hackathon 2026 (CaseGuard, first-round submission, not selected for the next stage) · Tatweer Hackathon 2026 (GreenBytes / Duroob)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img src="assets/divider-dark.svg" width="100%" alt="">
</picture>

## Contact

Open to a **16-week graduation internship** in embedded systems, robotics, hardware–software integration or applied AI.

<a href="mailto:rashidmehmoodmalik202@gmail.com">rashidmehmoodmalik202@gmail.com</a> · <a href="https://www.linkedin.com/in/rashid-malik-14510a351">LinkedIn</a> · <a href="https://github.com/rashidmalik121">GitHub</a>
