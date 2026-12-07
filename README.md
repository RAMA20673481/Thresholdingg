# Ex.No: 7 - HOUGH TRANSFORM
### Developed By : HARISH KUMAR S
### Register Number : 212224230091

### AIM :
To implement different image thresholding techniques using Python and OpenCV, such as Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding method.

### APPARATUS REQUIRED :
1. Computer or Laptop.
2. Python 3.x.
3. Jupyter Notebook.
4. OpenCV (cv2) library.
5. NumPy library.
6. Matplotlib library.
7. Input image file (ex.jpg).

### PROCEDURE :
1. Start the Jupyter Notebook environment.
2. Import the required libraries: OpenCV, NumPy, and Matplotlib.
3. Read the input image using the cv2.imread() function.
4. Convert the input image into a grayscale image using cv2.cvtColor().
5. Apply Global Thresholding to convert the grayscale image into a binary image using a fixed threshold value.
6. Apply Adaptive Thresholding to calculate different threshold values for different regions of the image.
7. Apply Otsu's Thresholding method to automatically determine the optimal threshold value.
8. Display the original grayscale image and the thresholded images using Matplotlib.
9. Compare the output images obtained from the different thresholding techniques.
10. Stop the program.

### Program :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Step 2: Read the image and convert to grayscale
image = cv2.imread('hari.jpeg')  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale
# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('on')
# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)
# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)

# Step 5: Use Otsu's method to segment the image
# Apply Otsu's method for optimal thresholding
_, otsu_thresholded = cv2.threshold(gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)


# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('on')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('on')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('on')

# Show the plot
plt.tight_layout()
plt.show()
```
### Output :

### Original Image 


<img width="299" height="393" alt="Screenshot 2026-11-17 224539" src="https://github.com/user-attachments/assets/7dc0441a-efc3-4c38-9950-45ddb0a102d6" />


### Global Thresholding, Adaptive Thresholding and Otsu's Thresholding


<img width="557" height="432" alt="Screenshot 2026-12-07 232342" src="https://github.com/user-attachments/assets/336bff15-67aa-4130-9136-6ed9f7f1bab7" />


### RESULT : 
Thus, the different image thresholding techniques, namely Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding, were successfully implemented using Python and OpenCV. The output images were displayed and compared successfully.
