# Face Recognition Demo

A simple face-recognition experiment built with **Python, OpenCV, DeepFace, FaceNet512, and Gradio**, running in **Google Colab**.

This project demonstrates how a newly captured webcam image can be compared with a reference photograph to determine whether both images likely show the same person. It was developed as a practical learning exercise, then extended into a discussion of biometric verification, liveness detection, and potential fraud scenarios in digital banking.

> **Demo / learning project only.** This notebook is not a production identity-verification system. It does not implement reliable liveness detection or presentation-attack detection (anti-spoofing), and it must not be used as the sole control for banking, access control, or other security decisions.

## What the application does

1. Upload a reference photograph.
2. Open the Gradio application and capture a webcam image or upload an image.
3. Use OpenCV's Haar Cascade classifier to check whether the image contains exactly one detectable face.
4. Use DeepFace with the **FaceNet512** model to compare the reference and captured images.
5. Display the result and the FaceNet512 distance.

Possible outcomes include:

- **IDENTIFIED: ANJAR** — DeepFace reports that the two detected faces match according to the model's configured threshold.
- **REJECTED: NOT ANJAR** — DeepFace reports that the faces do not match.
- **REJECTED: Face not detected** — OpenCV does not detect a face.
- **REJECTED: Multiple faces detected** — more than one face is detected.
- **REJECTED: Face unclear, covered, or too far sideways** — the recognition step raises an exception, for example when its face detector cannot process the image.

## Screenshots and illustrations

### 1. Normal face detection and recognition

The application detects a face and compares it with the reference photograph.

![Normal face recognition demonstration](detect1.png)

### 2. Covered face

When the face is substantially covered, the current OpenCV frontal-face detector may fail to detect it. In that case, the application rejects the image before attempting identity verification.

![Covered face demonstration](detect2-covered.png)

### 3. Reference and captured image analysis

This illustration explains the comparison workflow and the example FaceNet512 distance observed during the experiment.

![Face recognition similarity analysis](analysis.png)

The distance of **0.1685** shown in the illustration is an observed result from the experiment discussed in this project. It is not a universal score, confidence percentage, or a result guaranteed for every capture.

## How face recognition works

The important idea is that face recognition does not simply compare two photographs pixel by pixel. A recognition model converts a detected face into a numerical representation called a **face embedding**.

In this project, DeepFace uses the pretrained **FaceNet512** model:

1. The reference photograph is processed by the model.
2. The captured photograph is processed by the same model.
3. Each face is represented as a 512-dimensional embedding (a vector of numerical values).
4. DeepFace calculates the distance between the two embeddings.
5. The distance is evaluated against the model's configured threshold to produce a match or non-match decision.

Conceptually:

```text
Reference image ──> FaceNet512 ──> Reference embedding
                                      |
                                      | Compare distance
                                      |
Captured image  ──> FaceNet512 ──> Captured embedding
                                      |
                                      v
                           Match / No match
```

For the distance metric used in this comparison, a smaller distance generally indicates more similar embeddings. The threshold is model- and configuration-dependent. Do not interpret a distance such as `0.1685` as a percentage or as a calibrated probability of identity.

### Face detection is different from face recognition

These are separate steps:

- **Face detection:** Is there a face in the image, and where is it?
- **Face recognition / verification:** Does the detected face resemble the face in the reference image closely enough to pass the model's threshold?

The project uses OpenCV Haar Cascade for its initial face check, and DeepFace's OpenCV detector backend for the verification call. The first check is a simple frontal-face filter; it is not a dedicated mask detector or head-pose estimator.

## Technology stack

| Component | Role |
|---|---|
| Python | Application language |
| Google Colab | Notebook and execution environment |
| OpenCV | Image processing and Haar Cascade face detection |
| DeepFace | Face verification workflow |
| FaceNet512 | Pretrained face-embedding model |
| Gradio | Browser-based interface for image upload and webcam capture |

## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Open `facerecognition.ipynb` from this repository (or download and upload it to Colab).
3. Run the notebook cell.
4. When prompted, upload a clear reference photograph.
5. Open the Gradio share link generated by the notebook.
6. Grant camera permission to the **Gradio website** in your browser, then use the webcam or upload a test image.

The notebook installs its dependencies with:

```bash
pip install -q deepface gradio opencv-python-headless
```

The first run may take longer because DeepFace may need to download model weights.

## Experiments

Try different images while keeping the same reference photograph:

| Test condition | What to observe |
|---|---|
| Same person, normal appearance | Whether the face is detected and recognised |
| Same person, different clothing or background | Recognition despite non-facial image changes |
| Same person wearing glasses | Whether the model still finds a sufficiently similar face |
| Face partly covered by a mask or clothing | Whether the face detector and recognition model can still process the visible features |
| Face turned sideways or strongly tilted | Whether the frontal-face detector can detect the face |
| Different person | Whether verification returns a non-match |
| Printed photograph or video of the enrolled person | Whether the system incorrectly accepts a presentation attack |

Recognition can vary with image quality, lighting, camera angle, facial expression, occlusion, and the model's threshold. A failed detection or comparison is not proof that the person is an impostor; it may simply mean the image is unsuitable.

## Face recognition, liveness, and anti-spoofing

The banking-fraud discussion around this experiment highlights three different questions:

| Control | Question |
|---|---|
| Face detection | Is a face visible? |
| Face verification | Does this face match the enrolled reference? |
| Liveness / presentation-attack detection | Is the camera seeing a live person rather than a photo, replayed video, mask, or other spoofing presentation? |

**This repository implements basic face detection and face verification only.** It does not implement true liveness detection or reliable anti-spoofing.

For example, a fraudster could present a photograph of the enrolled person. Face recognition might find that the photograph matches the reference because the face depicted is the same. A separate presentation-attack detection mechanism is needed to assess whether the presentation is genuine. A simple blink or head-turn challenge can add friction to basic photo attacks, but by itself is not robust protection against replayed video or sophisticated synthetic media.

A banking-grade design would combine several controls, such as:

- Face verification against a securely enrolled biometric template.
- Validated liveness and presentation-attack detection.
- Device, session, and behavioural risk signals.
- Transaction-risk assessment and step-up authentication.
- A safe **inconclusive / retry / alternative verification** outcome when image quality or visibility is insufficient.

A covered face should not automatically be labelled as fraud or as a different person. The system may simply lack enough information to make a reliable decision.

## Limitations and responsible use

- This is a small educational prototype, not a certified biometric solution.
- Haar Cascade is a traditional frontal-face detector. It can miss faces at challenging angles, in poor lighting, or when facial features are obscured.
- The current code does not explicitly estimate head pose or detect face coverings. A rejection may occur because a detector cannot find a face, not because it has identified a mask.
- FaceNet512 distance is a model-specific comparison measure, not an identity probability.
- Face recognition can produce false matches (false acceptance) and incorrect rejections (false rejection).
- A static-photo test is not a substitute for a tested anti-spoofing solution.
- Use photographs only with appropriate permission. Treat reference images and derived biometric templates as sensitive data; do not publish real biometric data or use this demo for consequential decisions.

## Repository contents

```text
facerecognition/
├── README.md
├── facerecognition.ipynb
├── detect1.png
├── detect2-covered.png
└── analysis.png
```

## Learning objectives

By exploring this project, you can learn the distinction between:

1. Computer vision and face detection.
2. Face embeddings and similarity-distance comparison.
3. Face verification and identity claims.
4. Face recognition versus liveness detection and anti-spoofing.
5. Biometric error rates, usability, and fraud-risk controls.

The central lesson is that **recognising a face is not the same as proving that a live, authorised person is presenting that identity**. In a banking environment, biometrics should be one input to a broader authentication and fraud-risk process.

---

**Project:** [github.com/priandoyo/facerecognition](https://github.com/priandoyo/facerecognition)
