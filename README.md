# EXP 9: IMPLEMENTATION-OF-EROSION-AND-DILATION

**NAME : UDHAYA S**

**REG NO : 212225230287**

**DATE : 26-11-2027**

# Implementation of Erosion and Dilation Using OpenCV

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

## Software Required

1. Anaconda – Python 3.7
2. Jupyter Notebook / VS Code
3. OpenCV (`cv2`)
4. NumPy
5. Matplotlib

## Algorithm

**Step 1:** Import the required libraries: OpenCV, NumPy, and Matplotlib.

**Step 2:** Create a blank image using NumPy.

**Step 3:** Insert text onto the image using OpenCV's text drawing function.

**Step 4:** Display the original input image.

**Step 5:** Create a structuring element (kernel) of suitable size.

**Step 6: Image Erosion**
- Apply erosion using the created kernel.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

**Step 7: Image Dilation**
- Apply dilation using the same kernel.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

**Step 8:** Compare the original, eroded, and dilated images.

## Program:
~~~ PYTHON
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'UDHAYA S', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)

# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)

# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('oN')
~~~

## Output

### 1. Original Image
<img width="480" height="493" alt="image" src="https://github.com/user-attachments/assets/9838d466-5f5f-48fd-ab29-526d899e6870" />



### 2. Erosion
<img width="477" height="492" alt="image" src="https://github.com/user-attachments/assets/1b04f40d-7940-43dd-9b8e-516313be6e06" />

.

### 3. Dilation
<img width="485" height="505" alt="image" src="https://github.com/user-attachments/assets/c6ca8926-d2bc-4c2f-afba-364b8367d3be" />



## Result

Thus, the morphological operations **Erosion and Dilation** are successfully implemented using Python and OpenCV.
