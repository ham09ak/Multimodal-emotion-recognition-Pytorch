# Multimodal Emotion Recognition with PyTorch

An audiovisual emotion-recognition experiment using the RAVDESS dataset and
multiple fusion approaches. The original project notes report accuracy of
approximately 74%.

## Repository layout

```text
notebooks/                          Training and evaluation notebook
artifacts/checkpoints/              Saved model checkpoints
```

## Running the notebook

Open `notebooks/Multimodal_emotion_recognition_2022.ipynb` in Jupyter or
Google Colab. The notebook expects the RAVDESS dataset, annotations, and a
pretrained EfficientFace model to be available separately; its current paths
refer to Google Drive. Update those paths and install the notebook's Python
dependencies in your environment before running it.

The checkpoint files under `artifacts/checkpoints/` are existing saved model
artifacts; they are not the complete training dataset or pretrained backbone.
