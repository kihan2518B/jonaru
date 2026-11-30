# Jonaru: Real-Time Computer Vision Checkout System

Jonaru is a real-time, vision-based smart billing and automated checkout system. By replacing traditional manual scanning or slow image upload systems, Jonaru leverages a continuous frame-streaming model over WebSockets coupled with real-time object detection and tracking. This enables instant item detection and automated cart updates as items cross a virtual "red line."

---

## 🏗️ Overall Architecture

Jonaru follows a client-server architecture designed for high throughput, low latency, and ease of deployment.

```mermaid
graph TD
    A[Raspberry Pi Camera / Browser] -->|1. getUserMedia Video Feed| B(VisionStream Component)
    B -->|2. Resize 640px & JPEG 0.7| C{WebSocket Connection}
    C -->|3. Binary Frame Stream 6 FPS| D[FastAPI Backend - Docker]
    D -->|4. Decode cv2| E[YOLO Object Detector]
    E -->|5. Bounding Boxes| F[ByteTrack Tracker]
    F -->|6. Tracking ID + Class ID| G[Line Crossing Logic]
    G -->|7. Cart Event if Crossed| H[JSON Response]
    H -->|8. Bounding Boxes & Cart Events| C
    C -->|9. Draw Box & Add Item| I[Next.js UI & BillPage]
```

### 1. Frontend Client (`client/`)
* **Camera Capture & Downsampling:** Captures the camera stream using `getUserMedia`, resizes frames to `640px` width via an offscreen HTML Canvas, and compresses them to JPEG format (0.7 quality) to minimize network payload.
* **WebSocket Streaming:** Streams binary frame blobs over a persistent WebSocket connection at a controlled rate of `5–8 FPS`.
* **Real-Time Overlay:** Renders an overlay canvas with real-time bounding boxes, object trackers, and a virtual checkout "red line."
* **Cart Updates:** Listens to incoming cart events and translates class IDs into item quantities, showing immediate toast notifications and updating the bill summary.

### 2. Backend Server (`modal/`)
* **FastAPI Server:** Provides a high-performance ASGI server with endpoints for WebSocket streaming (`/ws/{store_id}`) and simple REST health checks.
* **YOLO Object Detection:** Runs a loaded YOLO model once in memory (using CPU-optimized PyTorch) to find bounding boxes, class labels, and confidence metrics on incoming frames.
* **ByteTrack Object Tracking:** Tracks objects across frames to assign unique, consistent `track_id` values.
* **Red-line Crossing Logic:** Monitors the trajectory (X-coordinate center) of tracked objects. If an object's center crosses the preconfigured X-boundary (`RED_LINE_X`), it triggers a cart event exactly once per unique ID.

---

## 🎯 Scope & Features

* **Real-time 6 FPS Processing:** Continuous, non-blocking video analysis at low latency (< 150ms round-trip).
* **Multi-Session Management:** Supports isolated, session-based state trackers per store (`store_id`), running parallel ByteTrack instances.
* **Virtual Checkout Boundary:** Uses single-crossing line logic (from left-to-right) to trigger add-to-cart operations, preventing duplicate scanning or double billing.
* **Resilient Connectivity:** Implements an exponential backoff reconnect mechanism on the frontend to automatically recover from network drops.
* **Developer-Friendly Setup:** Fully containerized development environment running Next.js and PyTorch CPU in a shared Docker network for instant setup.

---

## 🛠️ Technology Stack

| Component | Technology | Description |
|---|---|---|
| **Frontend Framework** | **Next.js (React 18)** | Application structure, routing, and user interface. |
| **Styling** | **Tailwind CSS** | Premium utility-first styling for a smooth user experience. |
| **Real-time Transport** | **WebSockets (Native Web API)** | Low-latency binary data transmission. |
| **Backend Framework** | **FastAPI (Python 3.10)** | Asynchronous REST & WebSocket server. |
| **Deep Learning Inference** | **Ultralytics YOLO** | Object detection library. |
| **Object Tracking** | **ByteTrack** | High-performance multi-object tracking implementation. |
| **Image Processing** | **OpenCV (headless)** | Rapid image decoding and frame manipulation on the backend. |
| **Containerization** | **Docker & Docker Compose** | Unified environment orchestration and networking. |

---

## 🚀 Setup & Execution

### Prerequisites
* [Docker](https://docs.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) installed.
* A webcam or integrated camera accessible by your browser.

### 1. Spin Up the Stack
Run the following command in the project root directory:
```bash
docker compose up --build
```

This will:
1. Build the **FastAPI backend** container (compiling CPU-only PyTorch and OpenCV dependencies).
2. Build the **Next.js frontend** container.
3. Establish a shared network (`vision-net`) where the frontend communicates with the backend WebSocket on `localhost:8000`.

### 2. Access the Application
* Open your browser and navigate to: **`http://localhost:3000/billing`**
* Allow camera permissions when prompted.
* The status indicator should turn green (**Connected**).

### 3. Verify Connection (Direct WebSocket Test)
You can run a validation script directly inside the backend container to verify Python packages and PyTorch configurations are operating as expected:
```bash
docker compose exec backend python test_ws.py
```
This sends a blank mock frame and verifies that the backend processes it and returns a JSON payload without errors:
```json
{
  "store_id": "store-test",
  "detections": [],
  "cart_events": []
}
```

---

## ⚙️ Configuration Parameters

You can customize the detection parameters by updating the environment variables in the `backend` section of the root `docker-compose.yml` file:

* `CONF_THRESHOLD`: Bounding box confidence filter (default: `0.35`).
* `RED_LINE_X`: The vertical boundary X-coordinate inside the 640px wide canvas (default: `150`).
* `MODEL_PATH`: Location of the trained weights file (default: `models/best.pt`).
* `MAX_SESSIONS`: Maximum concurrent store streams permitted (default: `100`).
