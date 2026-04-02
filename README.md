# 🏜️ Duality AI — Desert Segmentation Dashboard

Fully integrated dashboard + Flask backend that loads `best_model.pth` (DeepLabV3+ / ResNet-101) and serves real segmentation predictions to the UI.

## Folder Structure

```
desert_seg/
├── backend/
│   ├── app.py              ← Flask prediction server
│   ├── requirements.txt
│   └── best_model.pth      ← DROP YOUR MODEL HERE
└── frontend/
    └── index.html          ← Open this in a browser
```

## Quick Start

### 1. Place your model
```bash
# Copy best_model.pth into backend/
cp "C:\Users\HP\Downloads\best_model.pth" backend\
```

### 2. Install backend dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 3. Start the Flask server
```bash
python app.py
# → Server running at http://localhost:5000
# → Console will show: ✅ Model loaded in X.XXs  (61M params)
```

### 4. Open the dashboard
Open `frontend/index.html` in Chrome/Firefox.
- The header badge will show **🟢 MODEL LIVE** when connected
- Upload any desert image → real DeepLabV3+ segmentation runs
- All metrics (IoU, inference time, class coverage) update dynamically

---

## What's Dynamic (Backend-Powered)

| Feature | Static (no backend) | Live (with backend) |
|---------|---------------------|---------------------|
| Segmentation mask | Fake colored blocks | Real best_model.pth output |
| Mean IoU | Hardcoded 0.74 | Actual model prediction |
| Per-class IoU bars | Fixed values | Per-image real IoU |
| Inference time | Hardcoded 38ms | Real wall-clock latency |
| Confidence | Random 90% | Softmax mean probability |
| Dominant class | Random | True argmax from model |
| Class pixel coverage | Fixed % | Real pixel count from mask |
| Header stats | Hardcoded | Loaded from checkpoint metadata |

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Server status + model mode |
| `/model_info` | GET | Class list, params, device, checkpoint meta |
| `/predict` | POST | Image → mask + IoU + all metrics |
| `/predict_with_gt` | POST | Image + GT mask → real per-class IoU |

## Notes
- If `best_model.pth` is missing, the server runs in **DEMO mode** — all responses are plausible simulations.
- The model expects 10 output classes matching the Duality AI dataset class IDs.
- Backend must be on `localhost:5000` (or change `BACKEND_URL` in `frontend/index.html` line 1).
- For GPU inference, ensure CUDA is available: `nvidia-smi`.
