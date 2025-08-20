# **SAR-RF — Real-Time RF Signal Classification (DPU-FPGA & GPU)**

SAR-RF is an open project to detect and classify radio-frequency (RF) signals in real time for Search-and-Rescue (SAR) and other field operations. It targets edge deployment on two hardware families:

* DPU-FPGA (Xilinx/AMD Vitis-AI on Zynq/Kria/Alveo): ultra-low-latency, low-power inference.

* GPU (Jetson/desktop): flexible prototyping, accelerated training/inference.

The long-term goal is to embed the classifier on a drone (UAS) as part of a spectrum-awareness payload that can localize, log, and react to RF activity during missions.

![alt](https://github.com/1Px-Vision/SAR-RF-Real-Time-RF-Signal-Classification/blob/main/SAR_RF.jpg)

 ## **What this project does**

* Ingests baseband IQ from an SDR front-end.

* Preprocesses (resample, normalize, window to e.g. 1024×1×2 I/Q).

* Classifies modulation / waveform (e.g., BPSK, QPSK, GMSK, FM, OOK, OQPSK, 8PSK, 16QAM, AM-DSB-WC, AM-DSB-SC).

* Streams results (probabilities, top-k, confidence, SNR estimates) to a UI and/or mission computer over Ethernet or UART.

* Logs geo-tagged detections for after-action analysis (supports NMEA/GNSS).

## Why DPU-FPGA and GPU?

* **DPU-FPGA:** deterministic latency (<5–10 ms pipeline typical), single-digit watts, deployable on embedded SoCs (ZedBoard, Kria KV260). Ideal for airborne platforms with tight power budgets.

* **GPU:** rapid iteration, rich debugging/telemetry, easy scaling to larger models. Great for lab development and as a companion computer on UAS (e.g., Jetson Orin).

Both paths share the same model family; only the export/compile toolchain differs.

## **High-level architecture**

1. RF Front-End: SDR (e.g., RTL-SDR/HackRF/USRP) → complex baseband IQ.

1. Edge Preproc: channelization (optional), resample → fixed window (e.g., 1024).

1. NN Classifier:

1. DPU path: TensorFlow (logits-only) → Vitis-AI Quantizer (INT8) → .xmodel → VART runtime.

1. GPU path: ONNX → TensorRT (FP16/INT8) or PyTorch/TensorFlow runtime.

1. Postproc: softmax on host, smoothing over time, event logic.

1. Comms/UI: Ethernet REST/ZeroMQ/UDP; optional web UI (Dash/Plotly) with spectrum/waterfall and class bars.

1. (Planned) Geolocation: bearing/DoA fusion, TDoA with multiple nodes, map overlays.

## GPU deployment (overview)

* Export ONNX from training.

* Build a TensorRT engine (FP16/INT8) or run via PyTorch/TensorFlow.

* Serve an identical Ethernet API to the UI/mission computer.

## Real-time constraints & target metrics

* End-to-end latency (1×1024 window): ≤10 ms (goal, DPU) / ≤20 ms (GPU mobile).

* Throughput: ≥100 FPS per stream on embedded; scalable via batching on GPU.

* Power: <6–8 W (DPU SoC node), 15–30 W (Jetson class).

* Robustness: stable classification from −10 dB SNR upward with temporal smoothing.