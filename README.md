# 🔬 Noise, Filters & Thresholds: Image Processing Fundamentals for Bioimaging

How much does noise hurt a segmentation, and which filter repairs it best? This project adds **Gaussian** and **salt-and-pepper** noise to a microscopy-style image, compares **mean, median and Gaussian filters**, and **scores every filter with the mean squared error (MSE)** against the clean image. It then shows how noise and filtering affect **thresholding**.

![Filter comparison](images/mse_comparison.png)

## Key results

- **Salt-and-pepper noise:** a 3 × 3 **median filter** restores the image almost perfectly (MSE 1,098 → **19**), while a mean filter only smears the specks (141).
- **Gaussian noise:** median 5 (MSE 288) and Gaussian r = 1 (309) work best. Too large a filter (box r = 5, 718) loses more detail than it removes noise.
- **Denoise before thresholding:** a median filter cut the thresholding errors from 1,644 to **298 pixels** (−82%).

| Gaussian noise (σ = 60) | Salt-and-pepper + filters |
|---|---|
| ![](images/gaussian_noise.png) | ![](images/salt_pepper_filters.png) |

![Filters](images/filter_comparison.png)

**Thresholding a noisy image** (clean → Gaussian noise → salt & pepper → median filter, then threshold):

![Noise vs threshold](images/noise_vs_threshold.png)

## What's inside

| Step | Topic |
|---|---|
| 1–2 | Images as NumPy arrays, PIL vs NumPy dimensions, intensity histogram |
| 3–5 | Gaussian and salt-and-pepper noise; mean, median and Gaussian filters; effect of filter size; Gaussian kernel visualised |
| 6–7 | Automatic (mean) vs manual thresholding, thresholding noisy images |
| 8–10 | Inversion, grayscale → RGB, recolouring pixels with boolean masks |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook denoising_and_thresholding.ipynb
```

The `blobs.png` sample image is included in `data/`. Images created by the notebook are saved to `outputs/`.

## Tech stack

Python · NumPy · Pillow · scikit-image · Matplotlib

## Part of a series

| Project | Topic |
|---|---|
| [bioimage-denoising-thresholding](https://github.com/rislam21/bioimage-denoising-thresholding) | Noise, filters and thresholds |
| [microscopy-segmentation-enhancement](https://github.com/rislam21/microscopy-segmentation-enhancement) | Automatic thresholding, sharpening, edge detection |
| [bioimage-morphology-lab](https://github.com/rislam21/bioimage-morphology-lab) | Morphology, skeletons, dot blot quantification, watershed |
| [multidimensional-bioimage-analysis](https://github.com/rislam21/multidimensional-bioimage-analysis) | 3D/4D hyperstacks, projections, cell tracking |

*Based on exercises from a university Bioimage Informatics course, extended into standalone projects.*
