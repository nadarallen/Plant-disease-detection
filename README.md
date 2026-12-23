# Plant Disease Detection

Detects tomato leaf diseases from a photo of a leaf. A ResNet-50 model, fine-tuned on 11 tomato classes (10 diseases plus healthy), runs behind a FastAPI service. A React app lets you upload a leaf image and shows the predicted disease with its description, treatment steps and suggested supplements.

## Project Context and My Role

This is a team college project built by Anjan Thakur, Gaurav Choithramani and me (Allen Nadar). Credit for the project belongs to all three of us.

**My role (Allen Nadar):**

- Set up the repository and Git LFS for the trained model files.
- Updated the model in April 2025, including the training and validation scripts behind the final results below.

## Results

Latest validation run (`validation.log`, April 30, 2025), on the tomato validation set:

| Metric | Value |
|---|---|
| Accuracy | 96.02% |
| Precision | 0.963 |
| Recall | 0.960 |
| F1 score | 0.959 |

The confusion matrix, per-class accuracy and classification report are in `outputs/`.

**Classes:** Bacterial spot, Early blight, Late blight, Leaf mold, Powdery mildew, Septoria leaf spot, Spider mites (two-spotted spider mite), Target spot, Tomato yellow leaf curl virus, Tomato mosaic virus, and Healthy.

## Tech Stack

- **Model:** PyTorch and torchvision, ResNet-50 with transfer learning
- **Backend:** FastAPI and Uvicorn (`app/main.py`)
- **Frontend:** React (`frontend/`)
- **Disease and supplement data:** `app/files/disease_info.csv`, `app/files/supplement_info.csv`

## Project Structure

```text
app/             FastAPI service, trained model and disease info files
frontend/        React web app for uploading leaf images
models/          Model definition and saved weights
scripts/         Dataset loading
details/         Dataset split and verification helpers
data/Tomato/     Train, validation and test images
outputs/         Evaluation results (confusion matrix, per-class accuracy)
train.py         Training script
validate.py      Validation script
```

## Getting Started

The model weights are stored with Git LFS, so install Git LFS before cloning.

```bash
git clone https://github.com/nadarallen/Plant-disease-detection.git
cd Plant-disease-detection
git lfs pull
```

**Run the API** (starts on http://127.0.0.1:8000):

```bash
cd app
pip install -r requirements.txt
python main.py
```

**Run the web app** (starts on http://localhost:3000, in a second terminal):

```bash
cd frontend
npm install
npm start
```

**Train and validate the model** (from the repository root):

```bash
pip install -r requirements.txt
python train.py
python validate.py
```

## License

Released under the MIT License. See `LICENSE`.
