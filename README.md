# Raster Algorithms Visualized with Manim

[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Manim](https://img.shields.io/badge/Manim-Community-green?logo=python&logoColor=white)](https://www.manim.community/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-required-orange?logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)

Animated, step-by-step visualizations of classic computer graphics raster algorithms.
This project is designed for learning, demonstrations, viva preparation, and Computer Graphics coursework.

## Visualizations

| Algorithm | Source | Scene |
| --- | --- | --- |
| Digital Differential Analyzer (DDA) line | `dda_manim.py` | `GridLine` |
| Bresenham line | `Line.py` | `GridLine` |
| Midpoint circle | `Circle.py` | `GridCircle` |
| Midpoint ellipse | `Ellipse.py` | `GridEllipse` |
| Boundary fill | `Boundary.py` | `Boundary` |

The scenes highlight the algorithm's pseudocode, decision parameters, coordinate updates, and pixel placement as the animation runs.

> [Download or preview the combined raster demo](all_rasters_combined.mp4)

## Requirements

- Python 3.10 or 3.11
- Manim Community Edition
- FFmpeg available on `PATH`

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/ARBS-hmm/Raster.git
cd Raster
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 3. Install Manim

```bash
python -m pip install --upgrade pip
python -m pip install manim
```

Verify the installation:

```bash
manim --version
```

## Render an Animation

Use Manim's low-quality preview mode for fast iteration:

```bash
# DDA line
manim -pql dda_manim.py GridLine

# Bresenham line
manim -pql Line.py GridLine

# Midpoint circle
manim -pql Circle.py GridCircle

# Midpoint ellipse
manim -pql Ellipse.py GridEllipse

# Boundary fill
manim -pql Boundary.py Boundary
```

- `-p` opens the rendered video after completion.
- `-q` controls quality; `l` means low quality.
- Remove `-p` to render without automatically opening the video.

For a high-quality render, replace `-ql` with `-qh`:

```bash
manim -qh Circle.py GridCircle
```

## Extra Scenes

Stack demonstrations are also included:

```bash
manim -pql test.py StackDemo
manim -pql Stack.py StackedRectangles
```

## Combine Rendered Videos

After rendering the supported scenes, run:

```bash
python final.py
```

This uses FFmpeg to concatenate the available videos into:

```text
all_rasters_combined.mp4
```

The script reads videos from the corresponding `media/videos/<scene>/1080p60/` directories.

## Project Structure

```text
Raster/
├── .gitignore
├── README.md
├── Grid.py                 # Pixel grid helper
├── dda_manim.py            # DDA line visualization
├── Line.py                 # Bresenham line visualization
├── Circle.py               # Midpoint circle visualization
├── Ellipse.py              # Midpoint ellipse visualization
├── Boundary.py             # Boundary-fill visualization
├── Stack.py                # Stack animation scene
├── Stacklib.py             # Reusable Manim stack component
├── test.py                 # Additional stack demo
├── final.py                # FFmpeg video concatenation script
└── all_rasters_combined.mp4
```

## Learning Outcomes

- Understand how rasterization converts geometric coordinates into pixels.
- Compare incremental line algorithms and midpoint decision logic.
- Visualize eight-way circle and four-way ellipse symmetry.
- Observe stack behavior during an interactive boundary-fill process.
- Bridge textbook pseudocode with executable animation.

## Contributing

Contributions are welcome. Useful additions include:

- Additional raster and fill algorithms
- Improved code-line highlighting
- Configurable coordinates, radii, and colors
- Side-by-side algorithm comparisons
- Alternative render-quality presets

Keep code readable and add a short comment only where the visualization logic is not self-explanatory.

## License

No license has been declared for this repository. Use and distribution should be discussed with the repository owner until a license is added.
