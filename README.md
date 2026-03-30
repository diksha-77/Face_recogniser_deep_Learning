# Face Recognition System (Deep Learning)

This project is a real-time face recognition system built using **OpenCV and Deep Learning (CNN with TensorFlow/Keras)**.
It detects faces from images/webcam and predicts the identity of the person.

---

## Features

* Face detection using OpenCV
* Face recognition using CNN model
* Real-time prediction (webcam support)
* Supports multiple users
* Displays name of detected person

---

## Technologies Used

* Python
* OpenCV
* TensorFlow / Keras
* NumPy
* Matplotlib
* Deep Learning

---

## Project Structure

```
Face_Recogniser/
│
├── data/                               # Training images
├── face_model.h5                       # Trained deep learning model
├── haarcascade_frontalface_default.xml
├── face_recogniser.ipynb
└── README.md
```

---

## Dataset Format

Store images inside the `data/` folder in the following format:

```
name.id.imageNumber.jpg
```

### Example:

```
Diksha.1.1.jpg
ansh.1.2.jpg
manish.2.1.jpg
```

---

## How to Run

### 1. Install dependencies

```
pip install tensorflow opencv-python numpy pillow matplotlib
```

---

### 2. Train the model

Run the training code to generate:

```
face_model.h5
```

---

### 3. Run the project

Run the main notebook or script to start face recognition.

---

## Notes

* Ensure webcam access is enabled
* Dataset should contain multiple images per person
* Better accuracy with more diverse images

---

## Future Improvements

* Add GUI using Tkinter
* Improve accuracy using advanced models
* Deploy as a web application
