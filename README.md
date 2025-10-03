# Satellite Auto Registration

An automatic image registration pipeline for satellite imagery that aligns new satellite images to reference images using SIFT feature detection and homography-based warping.

---

##  Requirements

Install the required dependencies:

```bash
pip install opencv-python rasterio numpy
```

---

##  Methodology

### 1. Load Images
- Uses `rasterio` to read multi-band GeoTIFFs (16-bit format)
- Preserves metadata including CRS (Coordinate Reference System) and transform from the reference image
### 2. Preprocessing
- Extracts the first band from each image
- Normalizes pixel values and converts to 8-bit grayscale format for OpenCV compatibility
### 3. Feature Extraction (SIFT)
- Detects keypoints and computes descriptors in both images
- Visualizes keypoints with circles and orientation arrows
### 4. Feature Matching (FLANN)
- Uses FLANN (Fast Library for Approximate Nearest Neighbors) matcher
- Applies Lowe's ratio test to filter matches
- Retains only strong, reliable matches
### 5. Homography Estimation
- Estimates transformation matrix **H** using RANSAC algorithm
- Filters outliers to ensure robust alignment between images
### 6. Image Warping
- Applies the homography transformation to all bands of the new image
- Produces a registered image aligned to the reference coordinate system

---

## 📤 Data

| File | Description |
|------|-------------|
| `new_image.tif` | To be autogeoref file |
| `old_image.tif` | Served as the reference points for the new_image.tif |
| `template_keypoints.png` | Visualization of keypoints detected in the new image |
| `reference_keypoints.png` | Visualization of keypoints detected in the reference image |
| `matches.png` | Visualization of inlier matches between images |
| `registered_image.tif` | Final registered GeoTIFF aligned to the reference image |

---

##  Usage

1. Place your reference and new satellite images in the project directory
2. Run the auto-georeferencing script
3. Check the output directory for visualizations and the registered image

---

##  Notes

- The pipeline preserves geospatial metadata from the reference image
- RANSAC ensures robust handling of outliers in feature matching
- All bands are processed to maintain spectral information in the output