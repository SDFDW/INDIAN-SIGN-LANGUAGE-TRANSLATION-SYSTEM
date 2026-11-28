# Indian Sign Language to Regional Language Conversion

Real-time Indian Sign Language (ISL) detection using a YOLO model and a webcam. Detected signs are shown in **English, Hindi, Marathi, Punjabi or Tamil**, and a sequence of signs can be turned into a full sentence using Google Gemini.

## Features

- Live sign detection from the webcam with bounding boxes and translated labels
- Supported signs: numbers 1-9, Band Aid, Bye, Cough, Eat, Home, I, Like, Love, Request, Stop, What, When
- Language switching (English, Hindi, Marathi, Punjabi, Tamil)
- "Translate Sentence" button that builds a natural sentence from the last detected signs (Gemini)

## Project files

| File | Purpose |
|------|---------|
| `app.py` | Main desktop app (PyQt5 GUI) |
| `file.py` | Simpler version of the GUI app |
| `yolov8n.py` | OpenCV-only version (keys: `E` show signs, `C` change language, `Q` quit) |
| `DatasetCreation.py` | Capture your own training images from the webcam |
| `Sign_Lang_YOLOV8.ipynb` | Training notebook (YOLOv8) |
| `Model_Training_V12.ipynb` | Training notebook (YOLOv12) |
| `ADITYA_model_file.pt` | Trained model weights |
| `requirements.txt` | Python dependencies |

## Setup

1. Install Python 3.10 or newer and clone this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Put `ADITYA_model_file.pt` in the project folder (or set `MODEL_PATH` in `.env`).
4. Create your own Gemini API key at [Google AI Studio](https://aistudio.google.com/) and save it in a `.env` file:
   ```bash
   cp .env.example .env
   ```
   then edit `.env`:
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
5. (Optional, for non-English labels) Put the font files in `src/scripts/`: `Arial Unicode MS.ttf`, `NotoSansDevanagari-Regular.ttf`, `NotoSansGurmukhi-Regular.ttf`, `NotoSansTamil-Regular.ttf`. Noto fonts are free from [Google Fonts](https://fonts.google.com/noto). Without them, a default font is used and Indian-language text may not display correctly.

## Run

```bash
python app.py
```

## Training your own model

The notebooks download the dataset from Roboflow and ask for your own `ROBOFLOW_API_KEY` (set it as an environment variable, or enter it when prompted). To collect new images, run `python DatasetCreation.py`.

## Security note

Never commit API keys. This project reads keys from a `.env` file, which is listed in `.gitignore`.

## Credits

This project is based on the original *Indian-Sign-Language-To-Multiple-Regional-Language-Conversion* project by its original authors. Please see their repository for the original work.
