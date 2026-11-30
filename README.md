# Image Segmentation Using Thresholding Techniques in OpenCV

## Aim

To segment an image using Global Thresholding, Adaptive Mean Thresholding, Adaptive Gaussian Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Mean Thresholding
- Adaptive Gaussian Thresholding
- Otsu's Thresholding
- Comparison of Thresholding Techniques

## Software Used

- Anaconda – Python
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1: Import Required Libraries
Import OpenCV, NumPy, and Matplotlib libraries.

### Step 2: Load the Input Image
- Load the input image using OpenCV.
- Check whether the image is loaded successfully.
- Convert BGR image into RGB format.
- Display the original image.

### Step 3: Grayscale Conversion
- Convert the original image into grayscale.
- Display the grayscale image.

### Step 4: Global Thresholding
- Set a fixed threshold value of 127.
- Convert pixels into either black (0) or white (255).
- Display the result.

### Step 5: Adaptive Mean Thresholding
- Calculate the local mean value of neighboring pixels.
- Apply Adaptive Mean Thresholding.
- Display the segmented image.

### Step 6: Adaptive Gaussian Thresholding
- Calculate the weighted mean of neighboring pixels.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented image.

### Step 7: Otsu's Thresholding
- Automatically calculate the optimal threshold value.
- Apply Otsu's Thresholding.
- Display the result and threshold value.

### Step 8: Comparison
- Display all the thresholding results together.
- Compare the output images.

## Developed By

**Name:** G. Mithik Jain

**Register No:** 212224240087

## Program

### 1. Import Required Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

### 2. Original Image

```python
img = cv2.imread("image.png")

if img is None:
    raise FileNotFoundError("Image not found. Check the file path.")

img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")
plt.show()
```

<img width="515" height="321" alt="image" src="https://github.com/user-attachments/assets/b3fe70ca-aff6-43f4-b249-9e7b945a7f35" />


### 3. Original Grayscale Image

```python
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

plt.imshow(gray, cmap="gray")
plt.title("Original Grayscale Image")
plt.axis("off")
plt.show()
```
<img width="515" height="321" alt="image" src="https://github.com/user-attachments/assets/1391b2fd-377c-4b5b-8f77-4b1995675d65" />


### 4. Global Thresholding

```python
_, global_result = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY
)

plt.imshow(global_result, cmap="gray")
plt.title("Global Thresholding")
plt.axis("off")
plt.show()
```

<img width="515" height="321" alt="image" src="https://github.com/user-attachments/assets/348a3c6d-6c59-414e-8981-8b8a02ad470f" />


### 5. Adaptive Mean Thresholding

```python
mean_result = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

plt.imshow(mean_result, cmap="gray")
plt.title("Adaptive Mean Thresholding")
plt.axis("off")
plt.show()
```
<img width="515" height="321" alt="image" src="https://github.com/user-attachments/assets/1966f9b2-8775-4050-81ba-ecb147e27557" />


### 6. Adaptive Gaussian Thresholding

```python
gaussian_result = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

plt.imshow(gaussian_result, cmap="gray")
plt.title("Adaptive Gaussian Thresholding")
plt.axis("off")
plt.show()
```
<img width="515" height="321" alt="image" src="https://github.com/user-attachments/assets/e3391253-f2b1-44ad-abe2-1e7d2fae733c" />


### 7. Otsu's Thresholding

```python
otsu_value, otsu_result = cv2.threshold(
    gray,
    0,
    255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

plt.imshow(otsu_result, cmap="gray")
plt.title("Otsu's Thresholding")
plt.axis("off")
plt.show()

print("Optimal Threshold Value:", otsu_value)
```
<img width="515" height="321" alt="image" src="https://github.com/user-attachments/assets/5a29e8ba-fcff-4d39-a051-b8c0e753d714" />

### 8. Comparison of All Thresholding Techniques

```python
titles = [
    "Original Image",
    "Grayscale Image",
    "Global Thresholding",
    "Adaptive Mean Thresholding",
    "Adaptive Gaussian Thresholding",
    "Otsu's Thresholding"
]

images = [
    img_rgb,
    gray,
    global_result,
    mean_result,
    gaussian_result,
    otsu_result
]

plt.figure(figsize=(18, 10))

for i in range(len(images)):
    plt.subplot(2, 3, i + 1)

    if i == 0:
        plt.imshow(images[i])
    else:
        plt.imshow(images[i], cmap="gray", vmin=0, vmax=255)

    plt.title(titles[i], fontsize=12, fontweight="bold")
    plt.axis("off")

plt.suptitle(
    "Image Segmentation Using Thresholding Techniques",
    fontsize=20,
    fontweight="bold"
)

plt.tight_layout(rect=[0, 0, 1, 0.95])
plt.show()
```
<img width="1790" height="908" alt="image" src="https://github.com/user-attachments/assets/ab7c4fbe-d306-4346-b606-a134cc6c330d" />


## Result

Thus, image segmentation was successfully performed using Global Thresholding, Adaptive Mean Thresholding, Adaptive Gaussian Thresholding, and Otsu's Thresholding techniques using Python and OpenCV. The output images were displayed and compared.
