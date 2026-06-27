# Low-Level Vision From Scratch

Implementation of classical computer vision algorithms from scratch using Python and NumPy: edge detection, blob detection, corner detection, and scale-invariant feature extraction.

Goal is to understand the mathematical foundations behind modern computer vision by implementing every major component manually instead of relying on built-in library functions.

---

## Overview

Many modern computer vision systems are built upon classical feature extraction techniques developed long before deep learning. This project recreates several of these algorithms from first principles to better understand gradient estimation, multi-scale analysis, feature localization, and image representation.

Implemented algorithms include:

- Canny Edge Detection
- Laplacian of Gaussian (LoG)
- Multi-scale Blob Detection
- Harris Corner Detection
- SIFT (Scale-Invariant Feature Transform)

---

### Canny Edge Detection

Implemented the complete Canny pipeline from scratch:

- Gaussian smoothing
- Gradient computation
- Finite Difference operator
- Sobel operator
- Gradient magnitude and orientation
- Direction quantization (4 and 8 sectors)
- Non-Maximum Suppression
- Double Thresholding
- Iterative Hysteresis
- Comparison with OpenCV implementation

---

### Laplacian of Gaussian (LoG)

Implemented LoG using two different approaches:

- Gaussian smoothing followed by Laplacian
- Direct convolution using LoG kernel

Also includes:

- Numerical verification
- Runtime comparison
- Scale-space visualization
- Noise sensitivity analysis

---

### Multi-Scale Blob Detection

Implemented blob detection using normalized Laplacian responses.

Features include:

- Scale-space construction
- 3D Non-Maximum Suppression
- Multi-scale extrema detection
- Blob visualization with scale-dependent radii

---

### Harris Corner Detection

Implemented Harris Corner Detection from scratch.

Pipeline includes:

- Sobel gradients
- Structure tensor computation
- Gaussian smoothing
- Harris response calculation
- Non-Maximum Suppression
- Corner localization

Parameter analysis performed for multiple Harris constants.

---

### SIFT

Implemented core components of SIFT:

- Gaussian Pyramid
- Difference of Gaussian Pyramid
- Keypoint detection
- 3D extrema localization
- 128-dimensional descriptor generation
- Descriptor matching using Lowe's Ratio Test

---

## Algorithms

- Gaussian Filtering
- Sobel Operator
- Finite Difference Gradients
- Non-Maximum Suppression
- Double Thresholding
- Edge Tracking by Hysteresis
- Laplacian of Gaussian
- Scale-Space Theory
- Harris Corner Detection
- Difference of Gaussians
- SIFT Feature Descriptor

---

## Learning Outcomes

Practical experience with:

- Image gradient estimation
- Multi-scale feature detection
- Edge localization
- Corner detection
- Scale-space analysis
- Feature descriptors
- Classical computer vision pipelines
- Mathematical implementation of vision algorithms

---

## Results

The implementation was evaluated by comparing custom algorithms against OpenCV implementations where applicable.

Key observations include:

- Effect of Gaussian smoothing on gradient estimation
- Comparison between Sobel and finite difference operators
- Influence of directional quantization
- Runtime comparison of LoG implementations
- Effect of scale selection in blob detection
- Harris parameter sensitivity
- Scale-invariant keypoint extraction using SIFT

---

- Canny, J. (1986). A Computational Approach to Edge Detection.
- Lowe, D. G. (2004). Distinctive Image Features from Scale-Invariant Keypoints.
- Harris, C. and Stephens, M. (1988). A Combined Corner and Edge Detector.
