# SpotMicro-Plant: Crop-Inspecting Quadruped

- **Participant:** Ayesha Qureshi
- **Stage completed:** 2
- **Repository:** https://github.com/ayeshaq27/SpotMicro-Plant
- **Demo video:** Stage 2 is a design stage, so the full demo video comes with Stage 3. Stage 1 evidence: https://github.com/ayeshaq27/SpotMicro-Plant/tree/main/stage1/evidence
- **Community post:** https://discord.com/channels/1300358874280230994/1562841654505898034/1575735652274929674
- **License:** MIT

## Summary

I'm building a robot dog for farmers in Sindh, Pakistan. Many smallholder farms there grow several crops side by side, and a diseased plant can spread its problem before anyone notices. SpotMicro-Plant is a low-cost 12-servo quadruped that walks a crop row, looks at each plant with the RDK stereo camera, and sends the farmer a text and a voice note in Urdu or Sindhi through Uplift AI's Pakistani-language voice technology. Many farmers read little English, so a voice message in their own language is the part that actually reaches them.

Stage 1 gave the dog a brain: the RDK X5 was flashed, the GS130W stereo camera was running, and YOLOv8n was running on the BPU. Stage 2 turns that into a buildable system. The proposal sets measurable Stage 3 targets before anything is built. The architecture splits the work between the BPU (plant detection, disease classification, stereo depth) and a pinned real-time CPU core for the gait loop. The plan covers a 13-node ROS 2 graph with custom messages, a full BOM (about CAD $1,120, all of it already bought and received), a three-week roadmap to Dec 15, and five risks with dated pivot points.

Two things I learned in Stage 1 shaped this plan. Power is the scariest part of a 12-servo robot, so the servos and the computer each get their own regulator. And the 2-second delay I saw in the stock YOLO demo is now the first thing I'll measure and fix in Stage 3.

## Stage 3 Targets (set in Stage 2)

| Metric | Target |
|---|---|
| Plant detection on the BPU | ≥ 15 FPS at 640×480, mAP@0.5 ≥ 0.60 |
| Disease classification (38 PlantVillage classes, 14 crops) | ≥ 95 % top-1 on PlantVillage test, ≥ 55 % on PlantDoc field photos, ≥ 70 % on my own photos; INT8 drop ≤ 3 pts |
| Camera → diagnosis latency | ≤ 250 ms p95 (Stage 1 stock demo: ~2.2 s) |
| Locomotion | Crawl ≥ 3 cm/s for 3 m without falling; pitch/roll within ±10°; 50 Hz servo loop, jitter ≤ 5 ms |
| Safety | Safe stop ≤ 100 ms after e-stop or a tilt > 25° |
| Farmer alert | Voice note on the phone ≤ 60 s after diagnosis; 0 duplicates; queued while offline |
| End to end | 6-plant mock row: correct healthy/diseased status for ≥ 5/6 plants in 2 of 3 runs |
| Endurance | ≥ 15 min on one 2S 5200 mAh charge |

## Technical Highlights

- **RDK board / image:** RDK X5 (8GB), RDKOS 3.5.0, TogetheROS (ROS 2 Humble)
- **AI model and runtime:** Two stages on the BPU: YOLOv8n leaf detector (trained on PlantDoc), then a 38-class MobileNetV2/ResNet18 disease classifier (PlantVillage, fine-tuned on PlantDoc field images) on each leaf (both INT8 `.bin`, converted with OpenExplorer), plus StereoNet depth. Training is done on a laptop; Uplift AI TTS is the only runtime cloud call, and diagnosis works offline.
- **Sensors and actuators:** RDK Stereo Camera GS130W (MIPI), GY-521 MPU6050 IMU (I2C), 12× DS3225 25 kg servos on 2× PCA9685 (I2C 0x40/0x41), 16×2 status LCD; 2S LiPo → rocker switch → three buck converters (6 V / 6 V servo banks, 5.1 V for the X5)
- **ROS 2 design:** 13 nodes across drivers → perception → decision → control → outputs. Custom `spotmicro_msgs` (`PlantDiagnosis`, `FarmerAlert`, `RobotStatus`, `SynthesizeVoice` service, `InspectRow` action). The gait controller and servo driver share one `SCHED_FIFO` process pinned to its own core.
- **BPU evidence and performance:** Compute budget planned at BPU 40–65 % and CPU 25–40 %. Stage 1 confirmed YOLOv8n running on the BPU; Stage 3 will measure FPS, latency and BPU load on the board.

## Architecture

```mermaid
flowchart LR
  CAM["GS130W stereo camera"] --> DET["Plant detector<br/>YOLOv8n - BPU"] --> CLS["Disease classifier - BPU"] --> MM["Mission manager"]
  CAM --> DEP["Stereo depth - BPU"] --> MM
  IMU["MPU6050 IMU"] --> GAIT["Gait controller<br/>IK, 50 Hz, pinned core"]
  OP["Operator gamepad"] --> MM
  MM -->|cmd_vel| GAIT --> PCA["2x PCA9685 -> 12 servos"]
  MM -->|diagnosis| AL["Alert manager"] --> UPL["Uplift AI TTS"] --> PHONE["Farmer's phone<br/>text + voice note"]
  MM --> LCD["16x2 LCD"]
```

The camera feeds three BPU models. The mission manager decides when to stop and inspect a plant and when to raise an alert. Walking runs on its own real-time core so the AI can't make the dog stumble. Full module, compute, core-affinity and ROS 2 topic tables are in the proposal.

## Links and Evidence

- Stage 2 deliverables:
  - Roadmap: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage2/ROADMAP.md
  - Proposal (full Stage 2 document): https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage2/PROPOSAL.md
  - Concept, user and measurable goals: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage2/PROPOSAL.md#1-concept--application-design
  - Architecture (system flow, modules, compute, ROS 2 graph): https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage2/PROPOSAL.md#2-ai-system-architecture
  - Engineering plan (BOM, timeline, risks, repo structure): https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage2/PROPOSAL.md#3-engineering-plan
  - BOM: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage2/PROPOSAL.md#31-bill-of-materials
  - Risk analysis: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage2/PROPOSAL.md#33-risk-analysis-top-5
  - Diagrams: https://github.com/ayeshaq27/SpotMicro-Plant/tree/main/stage2/docs/images
- Stage 1 evidence:
  - Flash: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage1/evidence/flash_Pic.webp
  - SSH session: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage1/evidence/SSH_Pic.png
  - Stereo camera bring-up: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage1/evidence/Camera_Init.png
  - YOLO object detection: https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/stage1/evidence/yolo_detection_blurred.png
- Benchmarks: Stage 1 notes in the [README](https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/README.md); Stage 3 targets in the table above
- Documentation: setup, commands, dependencies and troubleshooting in the [README](https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/README.md); [stereo camera bring-up notes](https://github.com/ayeshaq27/SpotMicro-Plant/blob/main/docs/camera-setup.md)

## Known Limitations and Safety

- **This is still a design.** The Stage 3 targets above haven't been measured yet. On-board latency is the first measurement, because the stock demo lagged about 2 seconds.
- **The demo is indoors.** Stage 3 falls in a Toronto winter, so testing uses a mock row of potted tomato/pepper plants and printed held-out PlantDoc diseased leaves, not a field in Sindh. v1 classes come from PlantVillage, so they don't yet include cotton, wheat or rice.
- **I steer it between plants.** Fully autonomous travel between plants is a stretch goal; once a plant is in front of the robot, stopping, inspecting and alerting are automatic.
- **Power and motion safety:** the 2S LiPo is only charged in balance mode. The servos and the X5 have separate regulators. A physical rocker switch cuts all power, and a software e-stop or a tilt over 25° makes the robot sit down and turns off servo output. A watchdog holds the robot's pose if commands stop for 200 ms.


---

I agree that this showcase document may be used by the Robotics Dream Keeper Challenge organizers for program promotion, judging, and archives as described in the official README.
