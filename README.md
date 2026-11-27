![Speech Recognition System Banner](assets/banner.jpg)

# Audio Deepfake Detection & Speech Recognition System

End-to-end deep learning pipeline for classifying real vs. AI-generated (deepfake) speech.

## Overview
- **Datasets:** LJ Speech (13,100 real WAV files) + WaveFake / MelGAN (26,200 total audio samples)
- **Feature Pipeline (80 channels via Librosa):** 20 MFCC + 20 Δ MFCC + 20 Δ² MFCC + 12 Chroma + 7 Spectral Contrast + 1 RMS
- **Models:** CNN + BiLSTM and ResNet-50 / ResNet V3 (TensorFlow / Keras), achieving **~98% accuracy**

## Files
- `speech-recognition-models-documented.ipynb` — Full documented training & evaluation notebook
- `final-project-of-speech-recognition.ipynb` — Final project notebook
- `Speech Recognition System.pdf` — Project report / documentation
- `audio_deepfake_detection.pptx` — Presentation slides
