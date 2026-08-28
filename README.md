# Brain Disease Classification System

## Project Overview
This project focuses on the development of a Deep Learning application designed for automated brain disease classification from MRI scan images. By utilizing a custom Convolutional Neural Network (CNN) architecture, the system extracts critical structural features from medical imaging data to perform high-accuracy multi-class categorization. The core framework is integrated with a Flask web backend and hosted on cloud infrastructure to handle raw uploads, run real-time inference, and deliver instant clinical predictions with an evaluation accuracy of over 97%.

## Features
* Designed a dual-disease pipeline to classify Brain Tumors and Alzheimer's Disease stages.
* Built a custom 4-layer Sequential Convolutional Neural Network (CNN) using TensorFlow.
* Implemented OpenCV pipelines for uniform image resizing, format conversion, and pixel scaling.
* Optimized model performance and prevented overfitting using hyperparameter tuning.
* Deployed the application using Flask, utilizing AWS S3 buckets for secure storage.
* Classified brain scans into 8 distinct categories, including Glioma, Pituitary, and Dementia stages.

## Technologies Used
* Python
* TensorFlow & Keras
* OpenCV
* Flask
* AWS (S3, Amazon Linux)
* NumPy, Pandas & Matplotlib

## Project Structure
* `index.html` — Frontend layout component for user MRI scan uploads.
* `style.css` — Frontend styling for user input and classification results display.
* `app.py` — Backend Flask application handling user requests and model inference (`trained_model.h5`).
* `model_training.py` — Core script handling dataset processing, CNN training, and validation loops.
* `data_preprocessing.py` — Validation script to run local preprocessing and evaluate custom scan arrays.
* `model_testing.py` — Dedicated utility to execute batch evaluation metrics (Accuracy, Precision, Recall).
* `requirements.txt` — Logs environment dependencies for local environment configuration.
