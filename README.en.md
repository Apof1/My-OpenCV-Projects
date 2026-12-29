<p align="right"><a href="README.md"><img src="docs/dil/tr-off.svg" height="30" alt="Türkçe"></a> <a href="README.en.md"><img src="docs/dil/en-on.svg" height="30" alt="English"></a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/kapak-en-dark.svg">
  <img src="docs/kapak-en-light.svg" alt="My OpenCV projects" width="100%">
</picture>

The small Python experiments I started computer vision with. They all run on the computer's camera.

```mermaid
flowchart LR
    K[Camera] --> H[Convert to HSV] --> M[Colour mask] --> C[Find contours] --> S[Draw the result]
```

| Folder | What it does |
|---|---|
| [`parmaksay`](parmaksay) | Separates the hand with an HSV range set by sliders and counts open fingers from the gaps in its outline |
| [`red-detection`](red-detection) | Finds red and blue objects by HSV range and draws a box around them |
| [`yolov3`](yolov3) | YOLOv3 config and class names (the weights file is not in the repo) |

## Running

```
pip install opencv-python numpy
python parmaksay/main.py
```

Press `q` or `Esc` in the window to quit. Colour ranges depend on the light; if the object is not found, adjust the `lower` and `upper` values at the top of the file.

What came next: [Target Tracker](https://github.com/Apof1/HedefTakip)
