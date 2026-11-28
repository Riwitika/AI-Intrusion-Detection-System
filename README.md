<div align="center">

# 🚨 AI Intrusion Detection System

**Zero-Backend Edge AI Perimeter Security & Real-Time Tactical HUD**

A client-side optical surveillance command center performing real-time neural human detection directly in the browser via WebAssembly and Ultralytics YOLO11n ONNX inference—operating with zero cloud transmission, zero server latency, and 100% air-gapped privacy.

---

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![ONNX Runtime Web](https://img.shields.io/badge/ONNX%20Runtime-Wasm%20%7C%20WebAssembly-005CED?style=flat-square&logo=onnx&logoColor=white)](https://onnxruntime.ai/)
[![YOLO11n](https://img.shields.io/badge/Ultralytics-YOLO11n-00FFAA?style=flat-square&logo=yolo&logoColor=black)](https://github.com/ultralytics/ultralytics)
[![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Inference-green?style=flat-square)](https://github.com/Riwitika/AI-Intrusion-Detection-System)

</div>

<br />

## 🌟 Overview

Conventional video surveillance systems rely on streaming continuous high-bandwidth video feeds to remote cloud servers, incurring recurring bandwidth fees, latency delays, and severe privacy hazards.

**AI Intrusion Detection System** shifts neural perception entirely to client hardware:
- **100% Browser In-Memory Inference:** Evaluates video frames on-device using `onnxruntime-web` compiled to WebAssembly.
- **Lightweight YOLO11n Nano Model:** Pre-quantized neural weights optimized to run efficiently even on older dual-core CPUs without GPU acceleration.
- **Strict Human Isolation:** Filters specifically for COCO class `0` (`person`), eliminating false alerts caused by pets, vehicles, or environmental noise.
- **Cybersecurity Tactical HUD:** Renders dynamic emerald corner brackets, bounding contours, and real-time confidence metrics on a transparent HTML5 canvas overlay.

---

## 🏗️ In-Browser Inference Pipeline

```mermaid
flowchart LR
    subgraph ClientOptical["🎥 Optical Capture"]
        Cam[Hardware Webcam] -->|getUserMedia 30 FPS| Video[HTML5 Video Element]
    end

    subgraph WasmEngine["⚡ Browser WASM Inference Loop (150ms Throttled)"]
        Video --> Sample[Canvas Frame Extractor]
        Sample --> Letterbox[Resize & Normalize 640x640]
        Letterbox --> Session[ONNX Runtime WebAssembly Session]
        Session --> Model[YOLO11n ONNX Weights]
        Model --> RawTensors[Bounding Tensor Matrix]
        RawTensors --> Filter[Class 0 Person Filter + NMS]
    end

    subgraph HUD["🎯 Tactical HUD Rendering"]
        Filter --> BoundingBoxes[Target Coordinates & Conf %]
        BoundingBoxes --> Overlay[Canvas Tactical Reticles & Emerald Brackets]
        BoundingBoxes --> Telemetry[Person Counter & Alert Trigger]
    end

    style ClientOptical fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style WasmEngine fill:#1e1b4b,stroke:#10b981,color:#f8fafc
    style HUD fill:#1c1917,stroke:#ef4444,color:#f8fafc
```

---

## ⚡ Core Technical Features

- **Decoupled Optical Loop:** Video renders smoothly at `30 FPS` while the inference worker processes frames at an optimal `~6–7 FPS` (`150ms` cadence), maintaining buttery UI performance with zero CPU saturation.
- **Zero API or Server Costs:** Operates without Python, FastAPI, CUDA drivers, or hosted cloud endpoints. Runs entirely on static file hosting (Vercel, GitHub Pages).
- **Graceful Lifecycle Management:** Hardware camera media tracks automatically start upon arming and cleanly terminate (`track.stop()`) on disarm or scheduled timeout.
- **Tactical Cybersecurity UI:** Built with dark military-grade aesthetics, audio indicator states, and telemetry diagnostic panels.

---

## 💻 Tech Stack

- **UI & Presentation:** React 18, Vite, Lucide React, HTML5 Canvas API.
- **Edge Inference:** `onnxruntime-web` (WebAssembly Single-Threaded), Ultralytics YOLO11n ONNX.
- **Optical Ingestion:** Browser MediaDevices Web API (`navigator.mediaDevices.getUserMedia`).

---

## 🚀 Quickstart

```bash
# Clone the repository
git clone https://github.com/Riwitika/AI-Intrusion-Detection-System.git
cd AI-Intrusion-Detection-System

# Install packages
npm install

# Start local server
npm run dev
```

1. Open `http://localhost:5173` in any modern web browser (Chrome, Brave, Edge, Safari).
2. Allow webcam permissions when prompted.
3. Toggle the protection switch to **ACTIVE** to engage in-browser surveillance.

---

<div align="center">
<sub>Designed & Maintained by <a href="https://github.com/Riwitika">Riwitika</a></sub>
</div>
