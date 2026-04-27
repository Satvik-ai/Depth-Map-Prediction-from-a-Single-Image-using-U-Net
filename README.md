# 🌊 Depth Map Prediction from a Single Image using U-Net

> Monocular depth estimation using an encoder-decoder U-Net architecture trained on RGB images.

---

## 📌 Overview

This project implements **monocular depth estimation** — predicting a dense depth map from a single RGB image — using a **U-Net** convolutional neural network. Unlike stereo or LiDAR-based methods, this approach learns to infer 3D scene geometry from a single 2D image using supervised deep learning.

The U-Net architecture's skip connections preserve spatial detail at multiple scales, making it well-suited for pixel-wise regression tasks like depth prediction.

