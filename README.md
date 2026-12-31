# cv-voronoi-stained-glass

Voronoi tessellation mosaic sampling live colors with dark borders.

Live deployment: https://tanayprobo.github.io/cv-voronoi-stained-glass/

## Web (Full-Window)

Open the deployment URL above in a modern browser. It runs client-side with zero external dependencies and supports live camera (`Camera` / `Flip` / `Mirror`), image or video upload (or drag-and-drop), A/B split comparison, PNG snapshots, and WebM recording.

- `H`: Toggle HUD visibility
- `Space`: Hold to compare raw input
- `P`: Pause / resume
- `M`: Mirror camera
- `S`: Save PNG snapshot
- `F`: Fullscreen

## Local CLI (Python + OpenCV)

```bash
git clone https://github.com/tanayProbo/cv-voronoi-stained-glass.git
cd cv-voronoi-stained-glass
pip install -r requirements.txt
python main.py
```

Options:

```bash
python main.py --fullscreen
python main.py --input path/to/video_or_image
python main.py --demo --save-frame output.png --max-frames 30
```

CLI controls:

- `+`/`-`: Cell count
- `f`: Toggle fullscreen
- `s`: Save snapshot PNG
- `q` / `Esc`: Quit

## License

MIT
