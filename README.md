# Photo Sudoku Reader

A computer-vision project that processes a photo of a printed Sudoku puzzle. The current notebook implements image preprocessing, grid detection, cell extraction, and blank-versus-marked cell detection.

## Current implementation

The notebook, [`sudoku_reader.ipynb`](./sudoku_reader.ipynb), currently:

1. Loads `data/img1.jpg`, converts it to grayscale, and smooths it with a Gaussian blur.
2. Uses adaptive thresholding, Canny edges, and the Hough transform to analyze the grid.
3. Estimates the grid corners, applies a perspective warp, and divides the result into 81 cells.
4. Thresholds and morphologically cleans each cell.
5. Crops cell borders and uses connected components to classify each cell as empty or containing a mark. It prints a 9-by-9 occupancy grid and displays the cropped cells for visual inspection.

On the current `img1.jpg` sample, the blank-cell detector reports 48 empty cells and 33 marked cells. This is a blank-versus-marked check only; it does not identify which digit is present.

## Setup

Install the packages into the same Python environment selected as the notebook kernel. In a notebook cell, run:

```python
%pip install opencv-python numpy matplotlib
```

Restart the kernel after installation, then run the notebook cells from top to bottom. The OpenCV package is named `opencv-python` when installed with pip, but it is imported in Python as `cv2`.

## Running the notebook

Open `sudoku_reader.ipynb` in VS Code, select a Python kernel with the required packages, and choose **Run All**. The notebook uses a path relative to the `Sudoku-Reader` directory:

```python
image_path = "data/img1.jpg"
```

Change `image_path` to use another image in `data/`. The current `data/` folder contains `img1.jpg`, `img2.png`, and `img3.png`.

## Current limitations and remaining work

- The pipeline has been run on `img1.jpg`; the blank-cell threshold has not yet been validated across all available photos.
- Only three image files are currently present. The project description calls for at least 15 different puzzle photos and a separate digit test set.
- Digit recognition is not implemented. Training data generation and comparison of KNN, SVM, and a small neural network, with and without PCA, remain to be done.
- Sudoku solving and drawing the solution back onto the original photo are not implemented.
- Grid-detection rates, classifier accuracy and confusion matrices, and end-to-end solve counts have not yet been reported.
- The current image path and several processing parameters are fixed in the notebook; more varied photos may require tuning.

The implementation is an initial straight-photo pipeline, not yet the complete Sudoku reader described in the project goal.
