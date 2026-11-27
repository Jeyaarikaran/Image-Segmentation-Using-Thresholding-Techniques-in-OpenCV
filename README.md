# Image Segmentation Using Thresholding Techniques in OpenCV

## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Mean Thresholding
- Adaptive Gaussian Thresholding
- Otsu's Thresholding
- Comparison of Thresholding Techniques

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1: Import Required Libraries

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2: Load the Input Image

- Load the input image using OpenCV.
- Verify whether the image is loaded successfully.
- Convert the image from BGR to RGB format.
- Display the original image.

### Step 3: Grayscale Conversion

- Convert the input image into grayscale format.
- Display the grayscale image.
- Use the grayscale image as input for thresholding operations.

### Step 4: Global Thresholding

- Select a fixed threshold value of 127.
- Apply thresholding to separate foreground and background pixels.
- Assign pixel values as either 0 or 255.
- Display the thresholded image.

### Step 5: Adaptive Thresholding

- Compute local threshold values for different regions of the image.
- Apply Adaptive Mean Thresholding.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented images.

### Step 6: Otsu's Thresholding

- Automatically determine the optimal threshold value.
- Apply Otsu's thresholding technique.
- Display the segmented image.
- Print the calculated optimal threshold value.

### Step 7: Comparison of Thresholding Techniques

- Display the original image and grayscale image.
- Display all thresholded images using Matplotlib.
- Compare the effectiveness of different thresholding techniques.

## Developed By

### Name: JEYAARIKARAN P
### Register No: 212224240064


## Program

### 1. Import Required Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```



### 2. Original Image

```python
img = cv2.imread(r"C:\Users\admin\Downloads\chennai super kings.jpg")

if img is None:
    raise FileNotFoundError("Image not found. Check the file path.")

img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")
plt.show()
```

<img width="542" height="517" alt="image" src="https://github.com/user-attachments/assets/97ac380a-a745-485f-8401-9fda8f838dc1" />



### 3. Original Grayscale Image

```python
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

plt.imshow(gray, cmap="gray")
plt.title("Original Grayscale Image")
plt.axis("off")
plt.show()
```

<img width="607" height="513" alt="image" src="https://github.com/user-attachments/assets/43a2a79a-2396-4c54-93d8-c5110f59dbb5" />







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

<img width="631" height="492" alt="image" src="https://github.com/user-attachments/assets/f0322dc1-ad1d-466c-89c9-2b41a05de3a4" />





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

<img width="575" height="531" alt="image" src="https://github.com/user-attachments/assets/ef77d084-ee25-48ba-8f1f-7a865ef0e0bf" />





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

<img width="547" height="516" alt="image" src="https://github.com/user-attachments/assets/57473e12-9a96-48b8-96f1-f93f9b30a830" />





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

<img width="566" height="548" alt="image" src="https://github.com/user-attachments/assets/ec02fad5-33e4-4c72-a9fe-1fae10e36309" />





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

<img width="1053" height="622" alt="image" src="https://github.com/user-attachments/assets/2f6a7e33-aded-4f83-8dc8-da5a3e939106" />







## Result

Thus, image segmentation is performed using Global Thresholding,
Adaptive Mean Thresholding, Adaptive Gaussian Thresholding,
and Otsu's Thresholding techniques in OpenCV. The resulting
segmented images are displayed and compared to understand
the effectiveness of each thresholding technique.
