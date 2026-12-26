# Driver Drowsiness Detection System

A real-time driver monitoring system built with **Python, OpenCV, dlib facial
landmarks, SciPy and Flask**. It watches the driver through a webcam and raises
an audible and visual alarm when the driver's eyes stay closed too long, when
they yawn, or when their face leaves the camera view.

![states](https://img.shields.io/badge/states-ALERT%20%7C%20DROWSY%20%7C%20YAWNING%20%7C%20FATIGUE%20%7C%20DISTRACTED-blue)

---

## Features

| Feature | How it works |
|---|---|
| **Drowsiness alarm** | Eye Aspect Ratio (EAR) below a threshold for N consecutive frames |
| **Blink counting** | Short closures (2 frames up to the drowsy limit) count as blinks; blinks/min shown live |
| **Yawn detection** | Inner-lip Mouth Aspect Ratio (MAR) above a threshold for N frames |
| **Fatigue warning (PERCLOS)** | Percentage of frames with eyes closed over a rolling ~10 s window |
| **Distraction alarm** | No face detected for ~1.5 s (looking away / head dropped) |
| **Web dashboard** | Live annotated video, stats, EAR graph, alarm sound, adjustable thresholds |
| **Event logging** | Every alert saved to `logs/events.csv`, downloadable from the dashboard |
| **Desktop mode** | `detect_cli.py` runs in an OpenCV window without a browser |
| **Tests** | 17 unit tests for the maths and the alert logic (no camera needed) |

---

## Project structure

```
driver-drowsiness-detection/
├── app.py               # Flask web server + REST API + MJPEG video stream
├── camera.py            # Background thread: capture -> detect -> JPEG; CSV event log
├── detector.py          # DrowsinessDetector: dlib face/landmarks + alert state machine
├── metrics.py           # EAR / MAR formulas (NumPy + SciPy)
├── config.py            # All thresholds and settings in one place
├── detect_cli.py        # Stand-alone desktop version (OpenCV window)
├── download_model.py    # Downloads dlib's 68-landmark model
├── requirements.txt
├── templates/index.html # Dashboard page
├── static/css/style.css
├── static/js/app.js     # Polls the API, draws the EAR chart, plays the alarm
├── models/              # shape_predictor_68_face_landmarks.dat goes here
├── logs/                # events.csv is written here
└── tests/               # pytest unit tests
```

---

## Setup

**Requirements:** Python 3.9–3.12 and a webcam.

```bash
# 1. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate            # Windows
source venv/bin/activate         # macOS / Linux

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dlib landmark model (~100 MB)
python download_model.py
```

### If `pip install dlib` fails

dlib compiles from source and needs CMake and a C++ compiler. Easiest fixes:

- **Any OS:** `pip install dlib-bin` (prebuilt wheel, same `import dlib`), then
  install the rest with `pip install flask opencv-python numpy scipy pytest`.
- **Windows (build from source):** install *Visual Studio Build Tools* with
  "Desktop development with C++", then `pip install cmake dlib`.
- **Conda:** `conda install -c conda-forge dlib`.

### If `download_model.py` fails

Download `http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2`
manually, extract it (7-Zip on Windows, `bunzip2` on Linux/macOS), and put
`shape_predictor_68_face_landmarks.dat` inside the `models/` folder.

---

## Running

### Web dashboard

```bash
python app.py
```

Open **http://127.0.0.1:5000**, click **Start**, and allow the page to play
sound (the alarm is generated in the browser, no audio file needed).

Environment options:

```bash
CAMERA_INDEX=1 python app.py          # use a second camera
CAMERA_INDEX=clip.mp4 python app.py   # test with a recorded video
HOST=0.0.0.0 PORT=8000 python app.py  # reachable from other devices on the LAN
```
(On Windows PowerShell: `$env:CAMERA_INDEX=1; python app.py`)

### Desktop mode

```bash
python detect_cli.py              # q = quit, r = reset
python detect_cli.py --source clip.mp4
```

### Tests

```bash
pytest -v
```

---

## How it works

### 1. Pipeline

```
Webcam ─► OpenCV capture ─► resize + mirror ─► grayscale + histogram equalisation
       ─► dlib HOG face detector ─► dlib 68-point landmark predictor
       ─► EAR (eyes) + MAR (mouth) ─► temporal state machine ─► alarm / log / stream
```

The camera runs in a background thread so the Flask server stays responsive.
Flask serves the annotated frames as an MJPEG stream (`/video_feed`) and the
dashboard polls `/api/status` four times a second.

### 2. Facial landmarks

dlib's predictor returns 68 points (iBUG 300-W scheme). The system uses:

| Points | Region |
|---|---|
| 36–41 | right eye |
| 42–47 | left eye |
| 60–67 | inner lip |

### 3. Eye Aspect Ratio (Soukupová & Čech, 2016)

```
        ||p2 − p6|| + ||p3 − p5||
EAR = ─────────────────────────────
             2 · ||p1 − p4||
```

Distances are computed with `scipy.spatial.distance.euclidean`. EAR is about
0.3 for an open eye and falls toward 0 as the eye closes. It is a ratio, so it
does not depend on how close the driver sits to the camera. The two eyes are
averaged.

### 4. Mouth Aspect Ratio

```
        ||p61 − p67|| + ||p62 − p66|| + ||p63 − p65||
MAR = ─────────────────────────────────────────────────
                    3 · ||p60 − p64||
```

About 0 with the mouth closed, 0.2–0.3 while talking, 0.5+ while yawning.

### 5. Decision logic

| Condition | Result |
|---|---|
| EAR < 0.25 for 2 … 19 frames, then opens | blink counted |
| EAR < 0.25 for ≥ 20 frames (~0.7 s) | **DROWSY**: alarm |
| MAR > 0.50 for ≥ 15 frames | **YAWNING**: yawn counted |
| PERCLOS ≥ 30 % over last 300 frames | **FATIGUE** warning |
| No face for ≥ 45 frames (~1.5 s) | **DISTRACTED**: alarm |

Each event is reported once when it starts (not on every frame), logged to CSV
and shown in the dashboard. All thresholds can be tuned live with the sliders.

---

## REST API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/video_feed` | MJPEG stream of annotated frames |
| POST | `/api/start` | Open camera and start detection |
| POST | `/api/stop` | Stop detection and release camera |
| GET | `/api/status` | Current state, EAR, MAR, PERCLOS, counters, FPS |
| GET/POST | `/api/settings` | Read / update thresholds (JSON, values clamped to safe ranges) |
| POST | `/api/reset` | Reset counters |
| GET | `/api/events?limit=50` | Recent events (newest first) |
| GET | `/api/events.csv` | Download full event log |

---

## Tuning tips

- **Calibrate EAR per person.** Watch the live EAR graph with eyes open; set the
  threshold about 0.05–0.07 below that value. People with narrower eyes need a
  lower threshold.
- **Glasses / low light:** lower the EAR threshold slightly; use a front light.
  Histogram equalisation is already applied.
- **Slow PC:** reduce `FRAME_WIDTH` in `config.py` (e.g. 480). Because the
  thresholds are counted in frames, lower FPS means alarms take longer in
  seconds, so lower `ear_consec_frames` accordingly.
- **Camera placement:** in front of the driver at eye level (dashboard or
  behind the steering wheel), face fully visible.

## Limitations & future work

- dlib's HOG detector works best on near-frontal faces; extreme head turns
  read as "no face".
- Standard webcams don't see in the dark; an IR camera with IR illumination
  would allow night driving.
- Possible extensions: head-pose estimation (`cv2.solvePnP`) for nodding
  detection, a CNN eye-state classifier, a Raspberry Pi build with a buzzer
  on GPIO, SMS/telegram alerts to a fleet manager.

> This is an educational project and a driving aid, not a certified safety
> device. Never rely on it instead of rest.

## References

1. T. Soukupová and J. Čech, "Real-Time Eye Blink Detection using Facial
   Landmarks," 21st Computer Vision Winter Workshop, 2016.
2. V. Kazemi and J. Sullivan, "One Millisecond Face Alignment with an Ensemble
   of Regression Trees," CVPR 2014 (dlib's landmark predictor).
3. W. Wierwille et al., "Research on vehicle-based driver status/performance
   monitoring" (PERCLOS), NHTSA, 1994.
