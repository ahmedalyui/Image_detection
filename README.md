# Image detection with OpenCV

Two small OpenCV demos from my first AI project (2024): open an image, then run object detection on one.

## What it does

- `proj/1.py` - opens `proj/images/employee.png` and shows it in a window.
- `proj/2.py` - loads SSD MobileNet v3 (trained on COCO) with OpenCV's `dnn_DetectionModel`, runs it on `proj/images/CR7.jpg`, draws a box and a class label for every detection above 0.5 confidence, and shows the result.

`proj/files/` holds the model:

- `frozen_inference_graph.pb` - the trained `ssd_mobilenet_v3_large_coco_2020_01_14` model (13 MB). It is kept in the repo so both scripts run as they are: the TensorFlow model-zoo download this model came from no longer serves the file.
- `ssd_mobilenet_v3_large_coco_2020_01_14.pbtxt` - the matching graph config.
- `thing.names` - the COCO class names, in the order the model outputs them.

## How to run

1. `pip install opencv-python`
2. Run the scripts from inside `proj/`, because they use relative paths:

   ```
   cd proj
   python 1.py
   python 2.py
   ```

Press any key in the image window to close it.
