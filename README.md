# AI-Powered Digital Forensic System

A multimodal deepfake detection platform combining video, audio, and text analysis with a FastAPI backend and a React + TypeScript frontend.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Prerequisites](#prerequisites)
4. [Project Structure](#project-structure)
5. [Backend Setup](#backend-setup)
   - [1. Create virtual environment](#1-create-virtual-environment)
   - [2. Install dependencies](#2-install-dependencies)
   - [3. Place model files](#3-place-model-files)
   - [4. Run the FastAPI server](#4-run-the-fastapi-server)
6. [Frontend Setup](#frontend-setup)
   - [1. Install Node dependencies](#1-install-node-dependencies)
   - [2. Environment variables](#2-environment-variables)
   - [3. Run the dev server](#3-run-the-dev-server)
7. [API Reference](#api-reference)
8. [How the Pipeline Works](#how-the-pipeline-works)
9. [Troubleshooting](#troubleshooting)
10. [License](#license)

---

## Overview

This system analyses media files (video, audio, PDF, DOCX, TXT) for signs of AI-generated content / deepfakes using:

| Modality | Models |
|----------|--------|
| **Video** | Xception + Swin Transformer (frame-level) |
| **Audio** | CRNN on log-mel spectrograms |
| **Text** | RoBERTa + DeBERTa-v3 ensemble |

Results are fused with a weighted combination, and a detailed PDF forensic report is generated per case — with chain-of-custody logging, GradCAM visualisations, and explainability outputs.

---

## Architecture

```
input-canvas  (React + Vite + Tailwind)
      │  HTTP (fetch)
      ▼
AI-Powered-Digital-Forensic-System
  └── api.py          ← FastAPI server (this is what you run)
  └── main.py         ← Core pipeline (called by api.py)
  └── pipeline/       ← video / audio / text sub-pipelines
  └── models/         ← trained model weights (.pth files)
  └── input_pipeline/ ← file ingestion, OCR, ASR
  └── explainability/ ← GradCAM, Integrated Gradients
  └── report.py       ← PDF report generator
  └── output/         ← per-case results (created at runtime)
```

---

## Prerequisites

| Requirement | Version |
|-------------|---------|
| Python | 3.10 or 3.11 (recommended) |
| Node.js | 18 + |
| npm | 9 + |
| CUDA (optional) | 11.8 or 12.1 for GPU acceleration |
| ffmpeg | Required by Whisper ASR — [download](https://ffmpeg.org/download.html) |

> **Windows note:** Add `ffmpeg` to your PATH after installing it.

---

## Project Structure

```
project/
├── AI-Powered-Digital-Forensic-System/   ← Python backend
│   ├── api.py                            ← FastAPI server ← START HERE
│   ├── main.py                           ← Pipeline entry point (CLI / API)
│   ├── requirements.txt
│   ├── models/
│   │   ├── audio/
│   │   │   └── CRNN_aug_best_model.pth   ← required
│   │   ├── video/
│   │   │   ├── xception/
│   │   │   │   └── xceptionnet_best.pth  ← required
│   │   │   └── swin/
│   │   │       └── swin_best.pth         ← required
│   │   └── text/
│   │       └── config.json               ← required (points to model files)
│   ├── pipeline/
│   ├── input_pipeline/
│   ├── explainability/
│   ├── utils/
│   ├── report.py
│   └── output/                           ← created at runtime
│
└── input-canvas/                         ← React frontend
    ├── src/
    │   ├── lib/api.ts                    ← typed API client
    │   ├── pages/
    │   │   ├── Upload.tsx
    │   │   ├── MyFiles.tsx
    │   │   └── Reports.tsx
    │   └── components/dashboard/
    └── .env                              ← VITE_API_URL
```

---

## Backend Setup

### 1. Create virtual environment

```powershell
cd AI-Powered-Digital-Forensic-System

python -m venv venv
.\venv\Scripts\Activate.ps1        # PowerShell
# or: .\venv\Scripts\activate.bat  # CMD
```

### 2. Install dependencies

```powershell
pip install -r requirements.txt
```

> **GPU users:** Install a CUDA-compatible PyTorch wheel **before** running the above command.  
> Visit [https://pytorch.org/get-started](https://pytorch.org/get-started) and copy the matching pip command, for example:
> ```
> pip install torch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 --index-url https://download.pytorch.org/whl/cu118
> ```

### 3. Place model files

The pipeline needs trained model weights. Place them at the exact paths below (relative to the backend root):

```
models/
├── audio/
│   └── CRNN_aug_best_model.pth
├── video/
│   ├── xception/
│   │   └── xceptionnet_best.pth
│   └── swin/
│       └── swin_best.pth
└── text/
    └── config.json        ← must contain roberta_model_path, deberta_model_path, ensemble_weights
```

**Example `models/text/config.json`:**

```json
{
  "roberta_model_path":  "models/text/roberta_best.pth",
  "deberta_model_path":  "models/text/deberta_best.pth",
  "ensemble_weights": {
    "roberta": 0.5,
    "deberta": 0.5
  },
  "max_length": 512
}
```

### 4. Run the FastAPI server

```powershell
# From inside AI-Powered-Digital-Forensic-System/ with venv activated:
uvicorn api:app --reload --port 8000
```

The server starts at **http://localhost:8000**.  
Visit **http://localhost:8000/docs** for the interactive Swagger UI.

> **Note:** The first request will take a few minutes because Whisper, EasyOCR and the deep learning models are loaded lazily on first use.

---

## Frontend Setup

### 1. Install Node dependencies

```powershell
cd input-canvas
npm install
```

### 2. Environment variables

The `.env` file already contains the backend URL. To use a different port, edit:

```
VITE_API_URL=http://localhost:8000
```

### 3. Run the dev server

```powershell
npm run dev
```

Open **http://localhost:5173** in your browser (or the port shown in the terminal).

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Heartbeat — returns `{ status: "ok" }` |
| `POST` | `/analyze` | Upload a file (multipart/form-data, field name: `file`). Returns `{ job_id, filename, status }` |
| `GET` | `/status/{job_id}` | Poll status: `pending` → `running` → `done` \| `error` |
| `GET` | `/result/{job_id}` | Full JSON result (once status is `done`) |
| `GET` | `/report/{job_id}` | Download PDF forensic report |
| `GET` | `/jobs` | List all jobs (API session + CLI-run cases in `output/`) |

### Example: upload a file with curl

```bash
curl -X POST http://localhost:8000/analyze \
  -F "file=@path/to/video.mp4"
```

Response:
```json
{ "job_id": "abc123...", "filename": "video.mp4", "status": "pending" }
```

### Example: poll until done

```bash
curl http://localhost:8000/status/abc123...
# { "job_id": "...", "status": "running" }

curl http://localhost:8000/result/abc123...
# Full result JSON
```

---

## How the Pipeline Works

```
Upload file
    │
    ▼
detect_file_type()
    │
    ├── video → extract frames, audio, OCR → run_video_pipeline + run_audio_pipeline + run_text_pipeline
    ├── audio → run_audio_pipeline
    └── text  → extract_text → run_text_pipeline
    │
    ▼
fuse_results()  — weighted combination (Video 50%, Audio 30%, Text 20%)
    │
    ▼
generate_report()  — PDF with GradCAM images, confidence gauges, chain-of-custody log
    │
    ▼
output/<case_id>/
    ├── input/          original file copy
    ├── extracted/      audio, frames, text
    ├── results/        JSON outputs
    ├── explainability/ GradCAM / IG visualisations
    ├── logs/           chain_of_custody.json
    └── report/         forensic_report_<case_id>.pdf
```

---

## Troubleshooting

### `ModuleNotFoundError` on startup
Make sure your venv is activated and all packages are installed:
```powershell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### `ffmpeg not found` error (Whisper)
Install ffmpeg and add it to your PATH:
- Windows: https://www.gyan.dev/ffmpeg/builds/ → download `ffmpeg-release-essentials.zip`
- Unzip, copy `bin/ffmpeg.exe` to a folder in your PATH (e.g. `C:\Windows\System32\`)

### CORS errors in the browser
Check that `VITE_API_URL` in `input-canvas/.env` matches the port uvicorn is running on. The FastAPI server allows `localhost:5173` and `localhost:8080` by default.

### Model file not found
Verify your `models/text/config.json` has correct relative paths (relative to the backend root, where you run `uvicorn`).

### GPU / CUDA issues
To run on CPU only, PyTorch will fall back automatically. If you see CUDA errors, either install a compatible CUDA version or uninstall GPU PyTorch and reinstall the CPU version:
```
pip install torch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 --index-url https://download.pytorch.org/whl/cpu
```

### Port already in use
Change the uvicorn port:
```powershell
uvicorn api:app --reload --port 8001
```
Then update `VITE_API_URL=http://localhost:8001` in `input-canvas/.env`.

---

## License

This project is for academic / research purposes. All model weights must be obtained and used in compliance with their respective licenses.
