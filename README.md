# Criminal Identification Using ML and Face Recognition Techniques

## Project Overview
This project focuses on criminal identification using Machine Learning and Face Recognition techniques. It explores facial detection and recognition using Haar Cascade and Local Binary Patterns Histograms (LBPH) algorithms.

The system uses image processing techniques to detect faces and facial recognition methods to compare and identify individuals based on available trained facial data.

## Technologies and Algorithms
- Python
- Machine Learning
- Computer Vision
- OpenCV
- Haar Cascade Algorithm
- Local Binary Patterns Histograms (LBPH)

## Algorithms Used

### 1. Haar Cascade Algorithm
Haar Cascade is an object detection algorithm used for detecting faces in images and video streams.

**Key concepts:**
- Haar Features
- Integral Images
- AdaBoost Algorithm
- Strong Classifier
- Cascade Structure

**Working Process:**

1. Training Phase: Collect positive (face) and negative (non-face) images.
2. Feature Selection: AdaBoost selects important Haar features and combines weak classifiers into a strong classifier.
3. Cascade Structure: Classifiers are arranged in multiple stages to filter out non-face regions.
4. Detection Phase: A sliding window scans the input image, and regions passing the cascade stages are detected as faces.

**Important formulas:**

Haar Feature:

Feature = Sum(White Region) − Sum(Black Region)

Strong Classifier:

H(x) = Σ αₜhₜ(x)

Integral Image:

I(x,y) = Σ P(i,j), for i ≤ x and j ≤ y

### 2. Local Binary Patterns Histograms (LBPH)
LBPH is a face recognition algorithm that extracts local texture patterns from facial images and generates histograms for recognition.

**Working Process:**
1. Convert the input face image into grayscale.
2. Divide the image into smaller regions.
3. Extract Local Binary Patterns from each region.
4. Generate histograms representing facial texture.
5. Compare the histograms to recognize a matching face.

## Project Workflow
1. Input facial images.
2. Detect faces using Haar Cascade.
3. Extract facial features using LBPH.
4. Compare the extracted features with trained facial data.
5. Display the recognition result.

## Applications
- Face recognition systems
- Security and surveillance research
- Image-based identification
- Computer Vision applications

## Learning Outcomes
- Understanding Machine Learning concepts.
- Practical exposure to OpenCV.
- Understanding face detection and recognition.
- Learning Haar Cascade and LBPH algorithms.
- Applying image processing techniques.

## Future Enhancements
- Improve recognition accuracy.
- Develop a user-friendly interface.
- Integrate a secure database for authorized facial records.
- Evaluate performance under different lighting and image conditions.

## Note
This project is an educational demonstration of face detection and recognition. Recognition results should not be treated as proof of criminal identity or used as the sole basis for law-enforcement decisions.