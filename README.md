# Computer Vision Utilities

A set of easy-to-use utilities for computer vision projects. Load datasets, draw detections, annotate images or videos, and manage object detection workflows with minimal code.

---

## 🚀 Features

- Model-agnostic detection utilities
- Flexible annotation and visualization tools
- Dataset loading, splitting, merging, and saving (COCO, YOLO, Pascal VOC)
- Ready-to-use examples and Jupyter notebooks

---

## 💻 Installation

Requires **Python >=3.9**.

```bash
pip install .
```

Or, if published to PyPI:

```bash
pip install <your-package-name>
```

---

## 🔥 Quickstart

### Using with Detection Models

This library is model-agnostic. You can use outputs from any classification, detection, or segmentation model.

```python
import cv2
import cv_utils as cvu
from ultralytics import YOLO

image = cv2.imread("image.jpg")
model = YOLO("yolov8s.pt")
result = model(image)[0]
detections = cvu.Detections.from_ultralytics(result)

print(len(detections))
```

### Annotation Example

Draw bounding boxes or other annotations on images:

```python
import cv2
import cv_utils as cvu

image = cv2.imread("image.jpg")
detections = cvu.Detections(...)

box_annotator = cvu.BoxAnnotator()
annotated_frame = box_annotator.annotate(scene=image.copy(), detections=detections)
cv2.imwrite("annotated.jpg", annotated_frame)
```

### Dataset Utilities

Load, split, merge, and save datasets in supported formats:

```python
import cv_utils as cvu

dataset = cvu.DetectionDataset.from_coco(
    images_directory_path="data/train",
    annotations_path="data/train/_annotations.coco.json",
)

train_dataset, test_dataset = dataset.split(split_ratio=0.7)
```

---

## 📚 Documentation

- See the `docs/` directory for guides and API documentation.
- Example scripts are available in the `examples/` directory.
- Notebooks for interactive demos are in `docs/notebooks/`.

---

## 🧪 Testing

Run the test suite:

```bash
pytest
```