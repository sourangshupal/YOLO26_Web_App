<div align="center">

# 🎯 YOLO26 Web Application

[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.32-red?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109-green?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![YOLO](https://img.shields.io/badge/YOLO-26.0-orange)](https://docs.ultralytics.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**A high-performance, multi-task computer vision system powered by YOLO26 🚀**

**Two Deployment Options:** Interactive Web UI (Streamlit) • REST API (FastAPI)

</div>

---

## ✨ Features

<div align="center">

🔍 **Detect** objects with precise bounding boxes
🎨 **Segment** instances with pixel-perfect masks
🏷️ **Classify** images with top-k predictions
⚡ **Real-time** inference with optimized performance
🌐 **Two Interfaces** - Web UI and REST API
🐳 **Docker Ready** - Containerized deployment

</div>

### 🎯 Multi-Task Capabilities

| Task | Description | Output |
|------|-------------|---------|
| 🔍 **Object Detection** | Identify and localize objects | Bounding boxes with labels & confidence |
| 🎨 **Instance Segmentation** | Segment objects at pixel level | Colored masks with alpha blending |
| 🏷️ **Image Classification** | Classify entire image | Top-k predictions with confidence |

### 📦 Model Sizes

| Size | Speed | Accuracy | Use Case |
|------|-------|----------|----------|
| ⚡ **nano** | Fastest | Good | Real-time, default |
| 🚀 **small** | Fast | Better | Balanced |
| 💎 **medium** | Moderate | High | Recommended |
| 🔥 **large** | Slow | Higher | High accuracy |
| 👑 **xlarge** | Slowest | Highest | Maximum accuracy |

---

## 🚀 Quick Start

### 🖥️ Web UI (Streamlit)

```bash
# Install dependencies
pip install -r requirements.txt

# Run Streamlit app
streamlit run streamlit_app.py
```

👉 Open **http://localhost:8501** in your browser

### 🌐 REST API (FastAPI)

```bash
# Install dependencies (same as above)
pip install -r requirements.txt

# Run FastAPI server
uvicorn fastapi_app:app --reload --port 8000
```

👉 Visit **http://localhost:8000/docs** for interactive API documentation

---

## 🐳 Docker Deployment

### Streamlit

```bash
docker build -t yolo-streamlit .
docker run -p 8501:8501 yolo-streamlit
```

### FastAPI

```bash
docker build -f Dockerfile.api -t yolo-fastapi .
docker run -p 8000:8000 yolo-fastapi
```

---

## 📡 API Usage

### 🔌 Endpoints

- `POST /api/v1/detect` - 🔍 Object detection
- `POST /api/v1/segment` - 🎨 Instance segmentation
- `POST /api/v1/classify` - 🏷️ Image classification
- `GET /health` - 💚 Health check
- `GET /test` - 🧪 Interactive test client

### 📝 Example Request

```bash
curl -X POST "http://localhost:8000/api/v1/detect" \
  -F "file=@image.jpg" \
  -F "model_size=nano"
```

### 📨 Example Response

```json
{
  "success": true,
  "task": "detect",
  "model_size": "nano",
  "processing_time_ms": 245.3,
  "results": [
    {
      "label": "person",
      "confidence": 0.92,
      "box": [100, 150, 200, 300]
    }
  ],
  "image": {
    "format": "jpeg",
    "width": 1920,
    "height": 1080,
    "base64": "data:image/jpeg;base64,/9j/4AAQ..."
  }
}
```

---

## 📂 Project Structure

```
YOLO26_Web_App/
├── 🌐 streamlit_app.py           # Streamlit web interface
├── ⚡ fastapi_app.py              # FastAPI REST API
├── 🎯 simple_yolo_detector.py    # Core YOLO detector class
├── 🛠️ api_utils.py                # Image processing utilities
├── ⚙️ config.py                   # Configuration settings
├── 📋 requirements.txt            # Python dependencies
├── 🐳 Dockerfile                  # Docker config for Streamlit
├── 🐳 Dockerfile.api              # Docker config for FastAPI
├── 📁 static/
│   └── 🧪 test_client.html       # API test client
├── 📁 models/                     # YOLO model weights (auto-downloaded)
└── 📁 pred_images/                # Saved predictions
```

---

## 👨‍💻 Developer Usage

### 🔧 Using the Core Detector

```python
from simple_yolo_detector import SimpleYOLODetector
import cv2

# Initialize detector
detector = SimpleYOLODetector(task="detect", model_size="nano")

# Load image
image = cv2.imread("path/to/image.jpg")

# Perform detection
result_image, detections = detector.detect_objects(image)

# Save result
cv2.imwrite("output.jpg", result_image)
```

### 🎯 Available Tasks

1. **🔍 Detection**: `detector.detect_objects(image)`
2. **🎨 Segmentation**: `detector.segment_objects(image)`
3. **🏷️ Classification**: `detector.classify_image(image, topk=5)`

### 🔌 Integration Examples

**JavaScript/React**
```javascript
const formData = new FormData();
formData.append('file', imageFile);
formData.append('model_size', 'nano');

const response = await fetch('http://localhost:8000/api/v1/detect', {
  method: 'POST',
  body: formData
});

const result = await response.json();
console.log(`Found ${result.results.length} objects`);
```

**Python Requests**
```python
import requests

with open('image.jpg', 'rb') as f:
    response = requests.post(
        'http://localhost:8000/api/v1/detect',
        files={'file': f},
        data={'model_size': 'nano'}
    )

result = response.json()
print(f"Processing time: {result['processing_time_ms']}ms")
```

---

## 💻 Requirements

- 🐍 Python 3.12+
- 💾 4GB RAM minimum
- 🎮 GPU optional (CUDA-compatible for faster inference)

---

## 🙏 Acknowledgments

- 🎯 [Ultralytics YOLO26](https://docs.ultralytics.com/) - State-of-the-art computer vision models
- 🖥️ [Streamlit](https://streamlit.io/) - Interactive web UI framework
- 🌐 [FastAPI](https://fastapi.tiangolo.com/) - Modern REST API framework
- 📸 [OpenCV](https://opencv.org/) - Image processing library
- 🐳 [Docker](https://www.docker.com/) - Containerization platform

---

## 📄 License

This project is licensed under the **MIT License**

---

<div align="center">

**Made with ❤️ for computer vision enthusiasts**

⭐ Star this repo if you find it useful!

</div>
