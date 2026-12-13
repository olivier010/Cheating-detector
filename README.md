# AI Proctor - Cheating Detection System

A real-time exam-proctoring monitor built with **Python, OpenCV, and MediaPipe**.
It watches your webcam, flags suspicious behavior, and plays a **beep** alarm
inside a live HUD overlay.

## Features

- **Detects 5 violations**
  - No face in frame (`NO FACE DETECTED`)
  - Multiple people in frame (`MULTIPLE PEOPLE`)
  - Head turned left / right (`LOOKING LEFT` / `LOOKING RIGHT`)
  - Head up / down (`HEAD UP` / `HEAD DOWN` — looking at a phone or notes)
  - Eyes looking sideways (`EYES AWAY` — iris tracking)
- **Smart alarm:** a violation must last 1.5 s (`HOLD_SECONDS`) before it fires, so quick glances are ignored
- **Auto calibration:** learns your normal "looking at screen" pose over 45 frames at startup
- **Beep alert:** `pygame` tone, with Windows (`winsound`) and terminal-bell fallbacks
- **Evidence logging:** saves JPEG snapshots to `evidence/` and logs each alert to `cheating_log.csv`
- **Live HUD overlay:** webcam feed with corner face boxes, iris markers, status banner, yaw/pitch/gaze readout, and vertical risk bar

## Requirements

- **Python 3.11** (recommended; Python 3.9–3.11 supported — `mediapipe==0.10.21` is the latest release that includes `mp.solutions` and does not support Python 3.13+)
- A webcam

## Installation

Create a Python 3.11 virtual environment and install the pinned dependencies:

```bash
# Windows (with Python 3.11)
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3.11 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

## Run

```bash
python cheating_detector.py
```

Or without activating the virtual environment on Windows:

```powershell
.\.venv\Scripts\python.exe cheating_detector.py
```

Sit in front of the camera and look at your screen normally for about 2 seconds
while it calibrates.

## Controls

| Key | Action |
|-----|--------|
| `C` | Recalibrate |
| `R` | Reset alert count and risk score |
| `Q` or `ESC` | Quit |

## Settings

Edit the constants at the top of `cheating_detector.py`:

| Setting | Default | Meaning |
|---------|---------|---------|
| `CAMERA_INDEX` | `0` | Which webcam to use (try `1` if `0` fails) |
| `DISPLAY_SCALE` | `1.0` | Window display scale factor |
| `HOLD_SECONDS` | `1.5` | How long a violation must last before the alarm fires |
| `BEEP_COOLDOWN` | `2.0` | Minimum seconds between beeps |
| `CALIBRATION_FRAMES` | `45` | Number of frames used to compute the baseline pose |
| `YAW_LIMIT`, `PITCH_LIMIT`, `GAZE_LIMIT` | `0.13`, `0.12`, `0.16` | Sensitivity thresholds (lower = stricter) |
| `SAVE_EVIDENCE` | `True` | Save JPEG snapshots on alerts (`True` / `False`) |
| `EVIDENCE_DIR` | `"evidence"` | Folder where alert snapshots are saved |
| `LOG_FILE` | `"cheating_log.csv"` | CSV file where alert timestamps and reasons are logged |

## Output files

- `cheating_log.csv` — timestamp and violation type of every alert
- `evidence/` — JPEG snapshot taken at each alert

## How it works

MediaPipe Face Mesh gives 478 face landmarks (including the irises when
`refine_landmarks=True`). The program compares the nose position against the
face edges to estimate head yaw and pitch, and the iris position inside each
eye to estimate gaze. These values are compared against your calibrated
baseline; when one exceeds its limit for longer than `HOLD_SECONDS`, the alarm
fires.

## Limitations

- It only sees where your head and eyes point. It cannot see phones, notes, or screens.
- Strong glasses glare or poor lighting can reduce eye-tracking accuracy.
- Results are a rule-based estimate, so treat alerts as flags for review, not proof.

## Troubleshooting

- **`module 'mediapipe' has no attribute 'solutions'`**: newer MediaPipe versions (`0.10.30+` / `1.x`) removed `mp.solutions`. Use Python 3.11 and install the pinned dependencies with `pip install -r requirements.txt` (which installs `mediapipe==0.10.21` and compatible `numpy<2` packages).
- **Camera not opening:** change `CAMERA_INDEX`, or close other apps using the webcam.
- **No beep:** ensure `pygame` is installed (`pip install pygame`). On Windows it falls back to `winsound`, and otherwise to the terminal bell.
- **Too many false alarms:** raise the `*_LIMIT` values or `HOLD_SECONDS`.

## Ethics

Only use this with the consent of the people being monitored.
