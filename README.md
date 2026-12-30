# CV Motion Timelapse Maker

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **Smart keyframe gate that only captures frames when scene change exceeds your threshold.**

Category: **Computational Photography & Geometry**

## Features

- Avoids wasting storage on static frames in long timelapse sessions
- Measures normalized L1 scene difference between keyframes
- Displays capture count and live difference meter

## Installation

```bash
git clone https://github.com/tanayProbo/cv-motion-timelapse-maker.git
cd cv-motion-timelapse-maker
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `+`/`-`: Change trigger threshold
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
