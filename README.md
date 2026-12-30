# CV Voronoi Stained Glass

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-voronoi-stained-glass/)

> **Real-time Voronoi stained-glass mosaic filter with crisp leaded cell borders.**

Category: **Computational Photography & Geometry**

## Features

- Generates deterministic Voronoi tessellation colored by live frame samples
- Highlights cell boundaries in dark lead lines for stained-glass look
- Adjust cell density interactively


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-voronoi-stained-glass/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-voronoi-stained-glass.git
cd cv-voronoi-stained-glass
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

- `+`/`-`: Adjust tile count
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
