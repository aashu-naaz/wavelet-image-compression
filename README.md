# Wavelet-Based Image Compression Engine

A Python implementation of a 2D Discrete Wavelet Transform (DWT) image compression and reconstruction pipeline built for **Applied Signal & Image Processing**.

## Features
- **2D DWT Decomposition:** Multi-level wavelet decomposition using Haar and Daubechies (`db2`, `db4`) wavelets via `PyWavelets`.
- **Coefficient Thresholding:** Hard thresholding to zero out small high-frequency detail coefficients and achieve target compression ratios.
- **Inverse Reconstruction:** Full spatial reconstruction using Inverse 2D DWT (`waverec2`).
- **Quality & Compression Evaluation:** Automatic computation of **Peak Signal-to-Noise Ratio (PSNR)** and **Compression Ratio (CR)** across multiple benchmark images.

## Setup & Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
