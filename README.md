# Cricket player detection

YOLOv8n fine-tuned for 50 epochs at 640 px to detect cricket players.

**More:** https://m-abdullah-ab.vercel.app/notebooks

## Run it

Open `Player_Detection_system.ipynb` in Google Colab with a GPU. `requirements.txt` lists the packages it imports.

- Dataset: a YOLO-format folder named `Cricket Players.v1i.yolov11`, with its `data.yaml`, inside `DRIVE_DIR` (top of the notebook, default `/content/drive/MyDrive`).
- Weights: `yolov8n.pt` is downloaded automatically. Training writes `/content/runs/detect/train/weights/best.pt`.
- Test image: put your own `cric.jpeg` in `/content/`.

## Limits

- The dataset and trained weights are not in the repo.
- No metric was saved.
- GitHub Actions only checks that the code cells are valid Python (`pytest`). It does not run them.
