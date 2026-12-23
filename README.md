# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

## Program:
### Developed By 
### Name : Sasinthara S

### Register Number : 212223110045

```
# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Load the Face Image
faceImage = cv2.imread('sasi.jpeg')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")
Text(0.5, 1.0, 'Face')

faceImage.shape
(472, 354, 3)
#resized_faceImage.shape
faceImage.shape
(472, 354, 3)
# Load the Sunglass image with Alpha channel
glassPNG = cv2.imread('sunglass.png', cv2.IMREAD_UNCHANGED)

# Convert BGRA to RGBA before displaying
glassRGBA = cv2.cvtColor(glassPNG, cv2.COLOR_BGRA2RGBA)

plt.figure(figsize=[10, 5])
plt.imshow(glassRGBA)
plt.title("Sunglasses")
plt.axis("off")
plt.show()

# Resize the image to fit over the eye region
glassPNG = cv2.resize(glassPNG,(270,125))
print("image Dimension ={}".format(glassPNG.shape))
image Dimension =(125, 270, 4)
# Separate the Color and alpha channels
glassBGR = glassPNG[:,:,0:3]
glassMask1 = glassPNG[:,:,3]
# Display the images for clarity
plt.figure(figsize=[15,15])
plt.subplot(121);plt.imshow(glassBGR[:,:,::-1]);plt.title('Sunglass Color channels');
plt.subplot(122);plt.imshow(glassMask1,cmap='gray');plt.title('Sunglass Alpha channel');

 
# Naive replacement with transparent background
faceWithGlassesNaive = faceImage.copy()

# Resize sunglasses to match the selected eye region
y1, y2 = 200, 260
x1, x2 = 80, 280

# Extract the face region
eyeROI = faceWithGlassesNaive[y1:y2, x1:x2]

# Resize sunglasses to match eyeROI dimensions
glassBGR_resized = cv2.resize(
    glassBGR, (eyeROI.shape[1], eyeROI.shape[0])
)

glassMask_resized = cv2.resize(
    glassMask1, (eyeROI.shape[1], eyeROI.shape[0])
)

# Normalize alpha mask
alpha = glassMask_resized.astype(np.float32) / 255.0

# Expand alpha to 3 channels
alpha = cv2.merge([alpha, alpha, alpha])

# Blend sunglasses with face region
eyeROI = (
    eyeROI.astype(np.float32) * (1 - alpha)
    + glassBGR_resized.astype(np.float32) * alpha
)

# Convert back to uint8
faceWithGlassesNaive[y1:y2, x1:x2] = np.clip(
    eyeROI, 0, 255
).astype(np.uint8)

# Display final image
plt.figure(figsize=(10, 8))
plt.imshow(cv2.cvtColor(faceWithGlassesNaive, cv2.COLOR_BGR2RGB))
plt.title("Sunglasses Placement")
plt.axis("off")
plt.show()

# Resize sunglasses to match the eye region
faceWithGlassesArithmetic = faceImage.copy()

# Select eye region
y1, y2 = 200, 260
x1, x2 = 90, 270

eyeROI = faceWithGlassesArithmetic[y1:y2, x1:x2]

# Resize sunglasses and mask to eyeROI dimensions
glassBGR_resized = cv2.resize(
    glassBGR, (eyeROI.shape[1], eyeROI.shape[0])
)

glassMask_resized = cv2.resize(
    glassMask1, (eyeROI.shape[1], eyeROI.shape[0])
)

# Normalize mask between 0 and 1
glassMask = glassMask_resized.astype(np.float32) / 255.0

# Convert mask into 3 channels
glassMask = cv2.merge([glassMask, glassMask, glassMask])

# Convert images to float
eyeROI = eyeROI.astype(np.float32)
glassBGR_float = glassBGR_resized.astype(np.float32)

# Apply alpha blending
maskedEye = eyeROI * (1.0 - glassMask)
maskedGlass = glassBGR_float * glassMask

# Combine both images
eyeRoiFinal = maskedEye + maskedGlass

# Convert back to uint8
eyeRoiFinal = np.clip(eyeRoiFinal, 0, 255).astype(np.uint8)

# Display intermediate results
plt.figure(figsize=[18, 5])

plt.subplot(131)
plt.imshow(maskedEye.astype(np.uint8)[:, :, ::-1])
plt.title("Masked Eye Region")
plt.axis("off")

plt.subplot(132)
plt.imshow(maskedGlass.astype(np.uint8)[:, :, ::-1])
plt.title("Masked Sunglasses")
plt.axis("off")

plt.subplot(133)
plt.imshow(eyeRoiFinal[:, :, ::-1])
plt.title("Sunglasses Blended with Face")
plt.axis("off")

plt.show()

# Place blended sunglasses on the face
faceWithGlassesArithmetic[200:260, 90:270] = eyeRoiFinal

# Display final result
plt.figure(figsize=[12, 7])

plt.subplot(121)
plt.imshow(faceImage[:, :, ::-1])
plt.title("Original Image")
plt.axis("off")

plt.subplot(122)
plt.imshow(faceWithGlassesArithmetic[:, :, ::-1])
plt.title("Final Image with Sunglasses")
plt.axis("off")

plt.show()

```
## Output:

<img width="354" height="434" alt="download" src="https://github.com/user-attachments/assets/9cf9aaa6-1c29-4758-bc55-a4e1537a0c30" />

<img width="795" height="383" alt="download" src="https://github.com/user-attachments/assets/b33c0819-b130-4907-9702-c69332ec1a1a" />

<img width="1219" height="309" alt="download" src="https://github.com/user-attachments/assets/2e67f60e-2c35-46e0-b7d9-068764c2d81a" />

<img width="500" height="657" alt="download" src="https://github.com/user-attachments/assets/075696ae-5775-4cb2-b160-f1798a169a38" />

<img width="1415" height="162" alt="download" src="https://github.com/user-attachments/assets/98524619-48aa-442b-bb59-399f6d96a0b7" />

<img width="948" height="580" alt="download" src="https://github.com/user-attachments/assets/57705a07-791c-43ad-8eda-6de88ab5e823" />

## Result:

Program for adding Sunglasses to a Passport Photo Using OpenCV, Successfully executed.






