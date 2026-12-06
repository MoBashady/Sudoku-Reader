# Photo Sudoku Reader

A computer vision project developed using Python and OpenCV that automatically detects, recognizes, and solves printed Sudoku puzzles from photographs. The system combines image processing, machine learning, and backtracking to recognize the given digits, solve the puzzle, and overlay the missing numbers onto the original photograph.

## Current implementation

The notebook, [`sudoku_reader.ipynb`](./sudoku_reader.ipynb), currently:

1. Loads `data/img1.jpg`, converts it to grayscale, and smooths it with a Gaussian blur.
2. Uses adaptive thresholding, Canny edges, and the Hough transform to analyze the grid.
3. Estimates the grid corners, applies a perspective warp, and divides the result into 81 cells.
4. Thresholds and morphologically cleans each cell.
5. Crops cell borders and uses connected components to classify each cell as empty or containing a mark. It prints a 9-by-9 occupancy grid and displays the cropped cells for visual inspection.
6. Trains and compares K-Nearest Neighbors (KNN), Support Vector Machine (SVM), and Neural Network (NN) classifiers, each with and without Principal Component Analysis (PCA).
7. Uses recursive backtracking to solve the recognized puzzle and overlays the missing digits onto the original photograph.

## Dataset
The dataset contains 15 photographs of different printed Sudoku puzzles taken under varying camera angles and lighting conditions. Puzzles 1-10 are used for classifier training, and puzzles 11-15 are used for held out evaluation


On the current `img1.jpg` sample, the blank-cell detector reports 48 empty cells and 33 marked cells. This is a blank-versus-marked check only; it does not identify which digit is present.

## Setup

Install the packages into the same Python environment selected as the notebook kernel. In a notebook cell, run:

```python
%pip install opencv-python numpy matplotlib scikit-learn
```

Restart the kernel after installation, then run the notebook cells from top to bottom. The OpenCV package is named `opencv-python` when installed with pip, but it is imported in Python as `cv2`.

## Running the notebook

The notebook initially loads:
image_path = "data/img1.jpg"

To test another Sudoku photograph, change the path, for example:
image_path = "photos/sudoku11.jpeg"

For classifier training and evaluation, the project uses:
photos_manifest.csv — identifies image paths, puzzle IDs, and training/testing splits.
Sudoku_Puzzles_Ground_Truth.csv — contains the original puzzle digits and correct solutions.
photos/ — contains the 15 photographed Sudoku puzzles.

The notebook displays intermediate image-processing results, classifier comparisons, confusion matrices, and the solved Sudoku. Successful runs save the completed image as sudoku_solved_overlay.png.

## Results

Held-out digit recognition accuracy: 100% (160/160) across all six classifier configurations.

Training puzzles solved correctly: 10/10.

Held-out puzzles solved correctly: 5/5.

Photographs successfully processed: 15/15.

## Limitations

Although the system performed successfully on the collected dataset, unusual grid layouts, heavy perspective distortion, poor lighting, and unfamiliar digit fonts may affect performance. Incorrectly recognized digits can also produce invalid puzzles, which the backtracking solver rejects.
