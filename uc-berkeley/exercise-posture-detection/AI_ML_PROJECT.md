# AI/ML Project: Exercise Posture Detection

## Project Summary

This project builds an image-based exercise-form classifier that detects whether a posture is correct or incorrect for common exercises. It combines deep learning on raw images with pose-derived biomechanical features so the system can support both prediction and explanation.

## Business Problem

Fitness apps and coaching platforms can help more users exercise safely, but reliable form feedback is difficult without a trainer. An AI system that flags unsafe or incorrect posture could support home workouts, gym kiosks, wellness programs, and physical therapy tools.

## Machine Learning Framing

- **Task type:** Computer vision classification.
- **Primary target:** Correct versus incorrect exercise posture.
- **Secondary target:** Exercise type classification across squat, push-up, plank, and lunge.
- **Inputs:** Exercise images resized for model training plus pose keypoints extracted from MoveNet.
- **Primary decision:** Detect incorrect form and provide a posture-related explanation signal.

## Dataset

- **Source:** Pexels stock photos plus generated augmentations, as documented in the project README.
- **Local notebook:** `notebooks/exercise-posture-detection.ipynb`
- **Input examples:** `notebooks/input-poses/`
- **Important context:** Source image records and usage permissions should be verified before redistribution or production model training.

## Proposed Workflow

1. Load and validate images, filtering corrupted or unusable files.
2. Resize and normalize images for CNN training.
3. Extract pose keypoints with MoveNet.
4. Engineer biomechanical angle features for joints such as knee, hip, elbow, shoulder, and spine.
5. Train a Random Forest model on pose-derived features.
6. Train a CNN on raw images.
7. Compare a fusion model that averages CNN and pose-model probabilities.
8. Evaluate performance with F1, precision, recall, accuracy, and confusion matrices.
9. Report likely posture issues using pose-angle features as an explainability layer.

## Evaluation Plan

- Use F1 as the primary metric because false negatives and false positives both have real user costs.
- Use recall to reduce missed unsafe form.
- Use precision to avoid excessive false warnings.
- Review confusion matrices by exercise type.
- Test on images outside the training distribution before making any deployment claims.

## Feature Ideas

- Raw image pixels for CNN-based learning.
- MoveNet body keypoints.
- Knee, hip, elbow, shoulder, and spine angles.
- Exercise type signal.
- Camera orientation or image-quality metadata if available.
- Temporal movement features in a future video version.

## Deliverables

- Main notebook: `notebooks/exercise-posture-detection.ipynb`
- Requirements file: `requirements.txt`
- Stakeholder summary: `README.md`
- Project card: `AI_ML_PROJECT.md`
- Recommended output: form classification plus interpretable joint-angle signals.

## Responsible Use And Limitations

- Single-frame posture classification cannot fully evaluate movement quality, rep timing, fatigue, or load.
- A small augmented dataset can inflate performance if train/test examples are too visually similar.
- Fitness feedback can affect user safety, so the model should provide guidance rather than medical or professional training advice.
- A production system would need diverse data, consent-aware image handling, latency testing, and safety validation.

## Resume Bullet

Developed a computer vision posture-detection project combining CNN image classification, MoveNet pose features, Random Forest modeling, and fusion evaluation to classify exercise form and support explainable feedback.
