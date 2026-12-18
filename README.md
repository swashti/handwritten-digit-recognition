Adaptive Noise-Aware Preprocessing for Robust Handwritten Digit Recognition

Project Overview

This project focuses on handwritten digit recognition using image processing and a Convolutional Neural Network (CNN).

The main aim is to study how different types of noise affect digit recognition and how preprocessing methods can improve the results.

The project uses three types of noise:

- Gaussian Noise
- Salt-and-Pepper Noise
- Blur

Different preprocessing methods are tested, including Median Filter, Gaussian Filter, and Otsu Binarization.

An adaptive method is also used. It checks the noise type from the border pixels of an image and automatically selects a suitable filter.

The system is also tested on 80 real handwritten digits collected using a mobile phone camera.

Objective

The main objective of this project is to improve handwritten digit recognition by removing unwanted noise from images and preparing them for classification.

This type of system can be useful in applications such as automatic form processing.

What Was Done

1. A CNN model was trained using the MNIST dataset, which contains 60,000 training images and 10,000 testing images.

2. Three types of noise were added to the images:
   
   - Gaussian Noise
   - Salt-and-Pepper Noise
   - Blur

3. Different preprocessing methods were tested:
   
   - No Preprocessing
   - Median Filter (3×3)
   - Gaussian Filter (3×3)
   - Otsu Binarization

4. An adaptive preprocessing method was developed. It checks the border pixels of an image to estimate the noise type and selects a suitable method automatically:
   
   - Gaussian Noise → Gaussian Filter
   - Salt-and-Pepper Noise → Median Filter
   - Otherwise → No Filter
   
   No separate trained noise-classification model is required for this adaptive method.

5. The system was also tested on 80 real handwritten digits collected from two writers using a mobile phone camera.

Results (Final Run, Single Training Run)

- Clean MNIST test accuracy: 98.94%

### Average Accuracy Across 9 Noisy Conditions

| Method | Average Accuracy |
|:---|---:|
| No Preprocessing | 84.60% |
| Median Filter | 94.29% |
| Gaussian Filter | 93.61% |
| Otsu Binarization | 80.95% |
| Adaptive Method | 94.70% |

### Accuracy on 80 Real Handwritten Digits

| Method | Accuracy |
|:---|---:|
| No Preprocessing | 87.50% |
| Median Filter | 81.25% |
| Gaussian Filter | 85.00% |
| Adaptive Method | 87.50% |

Key Findings

- Different filters work better for different types of noise.
- Gaussian Filter works better for Gaussian Noise.
- Median Filter works better for Salt-and-Pepper Noise.
- No Filter gives better results for Blur in the tested conditions.
- Otsu Binarization gives the lowest accuracy for Gaussian Noise.
- The adaptive method achieved an average accuracy of 94.70% across the 9 noisy conditions.
- It performed slightly better than the best fixed filter without knowing the noise type in advance.
- On the 80 real handwritten digits, the adaptive method selected no filter. In this particular test, it maintained the original accuracy, while applying filters reduced the accuracy.

Limitations

- The improvement of the adaptive method is small and is based on a single training run.
- No confidence interval was calculated.
- The noise detector sometimes identifies clean MNIST images as Salt-and-Pepper Noise.
- The thresholds were selected manually and depend on the MNIST image layout.
- Only one type of noise was tested at a time. Mixed noise was not tested.
- The CNN was not trained using noisy images.
- The real handwritten digit dataset contains only 80 digits from two writers and one photograph.

Project Structure

```text
Project/
│
├── code/
│   ├── digit_recognition_fulls.ipynb
│   └── digits.jpeg
│
├── Module/
│   └── cnn_clean.keras
│
└── result/
    ├── accuracy_vs_level.png
    ├── before_after.png
    ├── confusion_matrix.png
    ├── real_digits_boxes.png
    ├── real_world_errors.png
    ├── results_adaptive.csv
    ├── results_levels.csv
    ├── results_real_world.csv
    ├── results_table.csv
    └── sample_images.png
```

How to Run

1. Open the notebook in Google Colab.
2. For the real handwritten digit test, upload "digits.jpeg" in the Colab Files section.
3. Go to Runtime → Run all.
4. The CNN model will be trained again when the notebook is run from the beginning.

Note: The results may be different when the model is trained again. To get the reported results, upload "cnn_clean.keras" from the "module" folder before running the notebook. The notebook will then load the saved model instead of training a new one.

Tools and Technologies

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- pandas
- scikit-learn
- Matplotlib
- Google Colab

Dataset

- MNIST Dataset: Used for training and testing the CNN model. It is loaded using "tensorflow.keras.datasets".
- Real Handwritten Digits: 80 handwritten digits collected from two writers using a mobile phone camera.
