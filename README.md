# More Detection With YOLO

This project is a small YOLO playground for comparing regular object detection with patch-based inference on high-resolution road images. It uses Ultralytics YOLO models and `patched_yolo_infer` to crop large images into overlapping tiles, detect objects on each crop, and merge detections back into one result.

## Demo

Place a result screenshot here:

![Patch-based detection result](docs/screenshots/patch-detection-result.png)

## What Is Inside

- `example_patch_based_inference.ipynb` - patch-based YOLO inference example.
- `test_image_road.png`, `image1.png` ... `image5.png` - local demo images.
- `.gitignore` - keeps heavy model weights and generated outputs out of Git.
- `requirements.txt` - Python dependencies for the notebook.

## Models Used Locally

The project was tested with these local weights:

- `yolov8m.pt`
- `yolov8m-seg.pt`
- `yolov9c.pt`
- `rtdetr-l.pt`
- `FastSAM-x.pt`

These files are intentionally ignored by Git because they are large. Download them locally before running the notebook, or update the notebook to use another model path.

## Setup

```bash
python -m venv env
env\Scripts\activate
pip install -r requirements.txt
```

## Run

Open [`example_patch_based_inference.ipynb`](example_patch_based_inference.ipynb) and run the cells.

The notebook uses a relative image path:

```python
img_path = "test_image_road.png"
```

The patch-based inference call uses local YOLO weights:

```python
element_crops = MakeCropsDetectThem(
    image=img,
    model_path="yolov8m.pt",
    segment=False,
    shape_x=600,
    shape_y=300,
    overlap_x=50,
    overlap_y=50,
)
```

## Screenshots for README

Save a screenshot with this exact path:

```text
docs/screenshots/patch-detection-result.png
```

GitHub will render it automatically in this README.

"# detection_more_with_yolo" 
