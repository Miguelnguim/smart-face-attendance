# Smart Face Attendance System

Desktop attendance management application based on face recognition, written in Python with a Tkinter interface.

## Origin

This project is based on an existing face recognition attendance template. I used it as a starting point for a tutoring project and worked on adapting it. The original author is not credited here because the template came without attribution; if you recognize it, please open an issue so that proper credit and licensing can be added.

## Features

- Administrator login screen
- Face enrollment: 30 face samples captured per person from the webcam, stored with an id and a name
- Model training from the enrolled faces (face encodings and a classifier)
- Real-time recognition that records attendance with date and time
- Unknown person handling
- Attendance and user management screens, with Excel export of reports

## Stack

Python, Tkinter, OpenCV, `face_recognition` (dlib), scikit-learn, TinyDB.

## Getting started

1. Install Python 3.12 and the build tools required by dlib (CMake, Visual C++ build tools on Windows).
2. Install the dependencies: `pip install -r requirements.txt`
3. Create your administrator accounts: copy `admin.json.example` to `admin.json` and change the password.
4. Enroll people with `python enroll.py`, then train the model with `python train_model.py`.
5. Launch the application with `python login.py`.

## Privacy

Face images, encodings, trained models, attendance records and administrator accounts are deliberately excluded from this repository (see `.gitignore`). Face data is biometric data: only collect it with the consent of the people concerned.

## Limitations

Educational project. Administrator passwords are compared in plain text in `admin.json`; hash them before any real use.
