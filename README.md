# Fire Detection (YOLO)

Real-time fire detection on video files or a webcam, using a YOLO model fine-tuned on a custom fire
dataset. It's an early computer-vision project: train on Colab, then run inference locally with
OpenCV.

<img width="1920" height="1080" alt="Fire detected and boxed in a recorded video" src="https://github.com/user-attachments/assets/414d45c4-f782-4011-a105-d4cff2b0b860" />

## How it works

1. **Data.** A custom fire image dataset with augmentations (flips, rotations, blur, noise), in
   `Data_Compressed.zip`.
2. **Training.** Ultralytics YOLO, fine-tuned on Google Colab with train/val/test splits
   ([notebook](https://colab.research.google.com/drive/1kd3Nz5G1t8b7MSVa9f2HvvbBUP_ChNnj?usp=sharing)).
   The trained weights are `fire.pt` (`fire1.pt` is an earlier run).
3. **Inference.** `fire.py` reads frames, resizes them to 640×480, runs the model and draws a box
   and confidence label for detections above 60%. `UI` is a Tkinter version with Start/Stop
   buttons.

## Run it

```bash
pip install ultralytics opencv-python cvzone
python fire.py
```

Edit the paths at the top of `fire.py` first: point `model_path` at `fire.pt` and the video at
`fire2.mp4` / `fire4.mp4`, or use `cv2.VideoCapture(0)` for a webcam. Press `s` to stop.

Results are in [`Demo_ScreenShots/`](Demo_ScreenShots), including a recorded demo video.

## Next steps

- An alarm or notification when fire is detected.
- Relative paths and a command-line argument for the video source.
