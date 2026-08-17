# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Hand-gesture-controlled LEDs: a Python script uses a webcam to detect which
fingers are raised and sends that state over serial to an Arduino, which
lights one LED per finger. Based on a YouTube tutorial that used the old
`mp.solutions.hands` mediapipe API.

## Repository layout

- `00/python_code2.py` — the PC-side script (OpenCV + MediaPipe Tasks API +
  pyserial).
- `00/hand_landmarker.task` — the MediaPipe hand-landmark model (gitignored;
  download it, see "Running it" below).
- `00/Arduino_code.ino` and `00/Arduino_code/Arduino_code.ino` — identical
  copies of the Arduino sketch (the subfolder copy is the one Arduino
  tooling expects, since a sketch file must live in a folder of the same
  name). Keep both copies in sync when editing.

## Architecture / data flow

1. `python_code2.py` opens the default webcam (`cv2.VideoCapture(0)`) and
   runs each frame through MediaPipe's `HandLandmarker` (Tasks API, VIDEO
   running mode) to get 21 hand landmarks per detected hand.
   **Note:** the legacy `mp.solutions.hands` / `drawing_utils` API used by
   the original tutorial was removed from mediapipe entirely (confirmed
   absent in both 1.0.1 and 0.10.35) — this script uses the current
   `mediapipe.tasks.python.vision.HandLandmarker` API instead, with a
   hand-drawn skeleton overlay (`draw_landmarks()`) replacing the removed
   `drawing_utils`.
2. `detect_fingers()` derives a 5-element up/down state
   `[thumb, index, middle, ring, pinky]` (1 = extended, 0 = curled) by
   comparing landmark y-coordinates (x-coordinate for the thumb).
3. The 5 bytes are written directly to the Arduino over a serial port
   (`serial.Serial(port='COM5', baudrate=9600)` — this port is
   machine-specific, see below).
4. `Arduino_code.ino` reads 5 bytes per loop from `Serial` and drives 5
   digital pins (`{8, 9, 10, 11, 12}`, one per finger) HIGH/LOW accordingly.

The finger order and pin order must stay aligned across both files — if you
reorder `finger_tips`/`finger_states` in Python, update `ledPins[]` in the
sketch to match, and vice versa.

## Running it

- **Python side**: run `pip install -r 00/requirements.txt` (installs
  `opencv-python`, `mediapipe`, `pyserial`). Download the model once:
  `curl -L -o 00/hand_landmarker.task "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/latest/hand_landmarker.task"`.
  Find the Arduino's serial port (`python -c "import serial.tools.list_ports as lp; [print(p.device, p.description) for p in lp.comports()]"`)
  and update the `port='COM5'` argument in `python_code2.py` to match before
  running `python 00/python_code2.py`. Press `Esc` in the video window to
  quit.
- **Arduino side**: the sketch must actually be flashed to the board — just
  having the right COM port does not mean the sketch is running on it. No
  Arduino IDE is required; `arduino-cli` works from this shell:
  `arduino-cli core install arduino:avr` (once), then from
  `00/Arduino_code/`: `arduino-cli compile --fqbn arduino:avr:uno .` and
  `arduino-cli upload -p COM5 --fqbn arduino:avr:uno .` (swap `arduino:avr:uno`
  for the actual board). Wire LEDs (with resistors) to pins 8–12.
- The Python script and Arduino sketch must run concurrently. Nothing else
  may hold the serial port open at the same time (Arduino IDE Serial
  Monitor, a second `python_code2.py` instance, `arduino-cli upload`) or
  both the Python write and any upload will fail with a "port already in
  use" / "access denied" error.

There is no build system, linter, or test suite in this repo.
