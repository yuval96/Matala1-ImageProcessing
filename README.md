# Matala 1 - Image Processing

Image processing assignment using NumPy and Matplotlib. The project explores grayscale conversion, downsampling, contrast enhancement and image rotation and alignment.

## Project structure

- `part1/` - Grayscale conversion and spatial resolution changes  
  - Subsampling by taking every Kth pixel  
  - Block averaging on KxK regions  
  - Analysis of trade off between image size and quality

- `part2/` - Intensity transformations and contrast enhancement  
  - Brightening and darkening functions  
  - Two region and three region contrast stretching  
  - Sigmoid S curves  
  - Gamma correction  
  - Exponential and logarithmic transformations  
  - Dynamic range compression and restoration using MSE

- `part3/` - Rotation and alignment  
  - `pad_img` for safe rotation without clipping  
  - Forward and backward rotation mappings  
  - MSE based search for the best rotation angle  
  - Downsampling to speed up angle search on large images  
  - Experiments on Einstein, mountain scene and cat images

## Requirements

- Python 3.x
- NumPy
- Matplotlib

Install with:

```bash
pip install numpy matplotlib
