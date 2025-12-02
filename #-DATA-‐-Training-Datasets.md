
This page provides a comprehensive overview of all datasets used to train the fall detection model, including examples, statistics, and download links.

---

## � Table of Contents

1. [Dataset Overview](#-dataset-overview)
2. [Dataset 1: URFD](#-dataset-1-urfd-university-of-rzeszow-fall-detection)
3. [Dataset 2: Le2i](#-dataset-2-le2i-fall-detection-dataset)
4. [Dataset 3: UCF101 Subset](#-dataset-3-ucf101-subset-non-fall-activities)
5. [Test Dataset](#-test-dataset-custom-videos)
6. [Pose Keypoint Format](#-pose-keypoint-format)
7. [Data Processing Pipeline](#-data-processing-pipeline)
8. [Interim Data - Extracted Keypoints](#-interim-data---extracted-keypoints)
9. [Processed Data - Training-Ready Datasets](#-processed-data---training-ready-datasets)
10. [Final Dataset Statistics](#-final-dataset-statistics)
11. [How to Download and Use](#-how-to-download-and-use)
12. [Dataset Citations](#-dataset-citations)
13. [Additional Resources](#-additional-resources)

---

## �📊 Dataset Overview

Our fall detection model was trained on **three major public datasets** totaling **964 videos** and **197,411 frames**:

| Dataset | Size | Videos | Falls | Non-Falls | Frames | Google Drive |
|---------|------|--------|-------|-----------|--------|--------------|
| **URFD** | 7.4 GB | 63 | 31 | 32 | 9,700 | [Download URFD](https://drive.google.com/drive/u/0/folders/1ymElQro04pJ2EkZOu3vnYv3ChCoUvgy3) |
| **Le2i** | 16 GB | 190 | 95 | 95 | 75,911 | [Download Le2i](https://drive.google.com/drive/u/0/folders/1CAdZP0K3X6TQrlFTqJ4Zh6hdFk5v84bg) |
| **UCF101 Subset** | 281 MB | 711 | 0 | 711 | 111,800 | [Download UCF101](https://drive.google.com/drive/u/0/folders/1_mxCJyx-oVFA86BEAZ7fbaMmfMf7-hrA) |
| **Test Videos** | 706 MB | 15 | 9 | 6 | 450 | [Download Test](https://drive.google.com/drive/u/0/folders/1GpUDUwpp-nlr8aeptb2PmYE4ULToMX_9) |
| **TOTAL** | **~24 GB** | **964** | **126** | **838** | **197,411** | - |

### Class Distribution

```
Fall Videos: 126 (13.1%)
Non-Fall Videos: 838 (86.9%)

Fall Frames: 34,801 (17.6%)
Non-Fall Frames: 162,610 (82.4%)
```

This realistic imbalance (16/84 split) reflects real-world scenarios where falls are rare events.

---

## 🎥 Dataset 1: URFD (University of Rzeszow Fall Detection)

### Overview

**URFD** is a widely-used fall detection benchmark dataset from the University of Rzeszów, Poland.

- **Videos:** 63 sequences (31 falls + 32 ADL)
- **Format:** PNG image sequences (640×480)
- **Frame Rate:** 30 FPS
- **Duration:** ~5-10 seconds per sequence
- **Size:** 7.4 GB
- **Subjects:** Multiple actors performing scripted falls and activities

### Fall Types (31 sequences)

1. **Forward Falls** - Falling forward onto knees/hands
2. **Backward Falls** - Falling backward onto back
3. **Sideways Falls** - Falling to left or right side
4. **Chair Falls** - Falling from sitting position
5. **Tripping Falls** - Stumbling and falling
6. **Fainting Falls** - Sudden collapse

### ADL Activities (32 sequences)

1. **Walking** - Normal walking patterns
2. **Sitting Down** - Controlled sitting motion
3. **Standing Up** - Rising from seated position
4. **Bending** - Bending to pick up objects
5. **Lying Down** - Controlled lying motion
6. **Crouching** - Squatting or crouching

### File Naming Convention

```
fall-01-cam0-rgb/    # Fall sequence 1
fall-02-cam0-rgb/    # Fall sequence 2
...
adl-01-cam0-rgb/     # ADL sequence 1
adl-02-cam0-rgb/     # ADL sequence 2
...
```

### Example Images

**Fall Example (fall-01):**
```
Frame 1-30:   Person standing upright
Frame 31-45:  Person begins to fall forward
Frame 46-60:  Person hits ground
Frame 61-90:  Person lying on ground
```

**ADL Example (adl-01 - Walking):**
```
Frame 1-150:  Person walking normally across room
```

### Statistics

```
Total Sequences: 63
├── Falls: 31 (49.2%)
└── ADL: 32 (50.8%)

Total Frames: ~9,700
├── Fall Frames: ~4,850 (50%)
└── ADL Frames: ~4,850 (50%)

Average Frames per Sequence: 154
Resolution: 640×480
FPS: 30
Storage: 7.4 GB
```

### Citation

```bibtex
@article{kwolek2014human,
  title={Human fall detection on embedded platform using depth maps and wireless accelerometer},
  author={Kwolek, Bogdan and Kepski, Michal},
  journal={Computer methods and programs in biomedicine},
  volume={117},
  number={3},
  pages={489--501},
  year={2014},
  publisher={Elsevier}
}
```

### Download Links

- **Google Drive:** [Download URFD](https://drive.google.com/drive/folders/YOUR_URFD_FOLDER_ID)
- **Original Source:** http://fenix.univ.rzeszow.pl/~mkepski/ds/uf.html

---

## 🏠 Dataset 2: Le2i Fall Detection Dataset

### Overview

**Le2i** is a comprehensive fall detection dataset from the University of Burgundy, France, featuring realistic home and office environments.

- **Videos:** 190 videos (95 falls + 95 ADL)
- **Format:** AVI video files
- **Frame Rate:** 25 FPS
- **Resolution:** Various (320×240 to 640×480)
- **Duration:** Variable (10-60 seconds per video)
- **Size:** 16 GB
- **Scenarios:** 6 different environments (Home, Coffee room, Lecture room, Office)

### Scenarios (6 environments)

1. **Home_01** - Home environment with furniture (47 videos)
2. **Home_02** - Different home layout (48 videos)
3. **Coffee_room_01** - Office coffee room (31 videos)
4. **Coffee_room_02** - Different coffee room (32 videos)
5. **Lecture_room** - University lecture hall (16 videos)
6. **Office** - Office workspace (16 videos)

### Fall Types

1. **Forward Falls** - Falling forward
2. **Backward Falls** - Falling backward
3. **Lateral Falls** - Falling sideways
4. **Syncope** - Sudden fainting/collapse
5. **Chair Falls** - Falling from chair

### ADL Activities

1. **Walking** - Normal walking
2. **Sitting** - Sitting down on chair/sofa
3. **Standing** - Standing still
4. **Bending** - Bending to pick objects
5. **Lying** - Lying down on bed/sofa
6. **Crouching** - Squatting/crouching
7. **Sitting on floor** - Sitting on ground

### File Naming Convention

```
Coffee_room_01_video (1).avi
Coffee_room_01_video (2).avi
Home_01_video (1).avi
...
```

### Annotation Files

Each video has a corresponding `.txt` annotation file:

```
Coffee_room_01_video (1).txt
Content: 150-200
Meaning: Fall occurs from frame 150 to frame 200
```

### Example Videos

**Fall Example (Coffee_room_01_video (5)):**
```
Frames 1-120:   Person walking in coffee room
Frames 121-145: Person begins to fall backward
Frames 146-180: Person hits ground
Frames 181-250: Person lying on ground
```

**ADL Example (Home_01_video (10) - Sitting):**
```
Frames 1-80:    Person standing
Frames 81-120:  Person sits down on chair (controlled)
Frames 121-300: Person sitting normally
```

### Statistics

```
Total Videos: 190
├── Falls: 95 (50%)
└── ADL: 95 (50%)

Total Frames: 75,911
├── Fall Frames: ~29,951 (39.4%)
└── ADL Frames: ~45,960 (60.6%)

Average Frames per Video: 400
Resolution: 320×240 to 640×480
FPS: 25
Storage: 16 GB
```

### Why Le2i is Valuable

- ✅ **Realistic Scenarios:** Real home and office environments
- ✅ **Large Scale:** 190 videos with diverse falls
- ✅ **Multiple Environments:** 6 different scenarios
- ✅ **Annotated:** Frame-level fall annotations
- ✅ **Challenging:** Occlusions, lighting variations, camera angles

### Citation

```bibtex
@inproceedings{charfi2012definition,
  title={Definition and performance evaluation of a robust SVM based fall detection solution},
  author={Charfi, Imen and Miteran, Johel and Dubois, J{\'e}r{\^o}me and Atri, Mohamed and Tourki, Rached},
  booktitle={2012 Eighth International Conference on Signal Image Technology and Internet Based Systems},
  pages={218--224},
  year={2012},
  organization={IEEE}
}
```

### Download Links

- **Google Drive:** [Download Le2i](https://drive.google.com/drive/folders/YOUR_LE2I_FOLDER_ID)
- **Original Source:** http://le2i.cnrs.fr/Fall-detection-Dataset?lang=fr

---

## 🏃 Dataset 3: UCF101 Subset (Non-Fall Activities)

### Overview

**UCF101** is a large-scale action recognition dataset. We selected **7 classes** of non-fall activities to balance our dataset and reduce false positives.

- **Videos:** 711 clips
- **Format:** AVI video files
- **Frame Rate:** 25-30 FPS
- **Resolution:** 320×240
- **Duration:** 5-10 seconds per clip
- **Size:** 281 MB
- **Label:** All labeled as non-fall (0)

### Selected Classes (7 classes, ~101 videos each)

1. **ApplyEyeMakeup** (101 videos) - Person applying makeup
2. **BodyWeightSquats** (102 videos) - Squatting exercises
3. **JumpingJack** (101 videos) - Jumping jack exercises
4. **Lunges** (102 videos) - Lunge exercises
5. **MoppingFloor** (101 videos) - Mopping/cleaning floor
6. **PullUps** (102 videos) - Pull-up exercises
7. **PushUps** (102 videos) - Push-up exercises

### Why These Classes?

These activities were chosen because they:
- ✅ **Resemble falls** - Rapid body movements, crouching, lying down
- ✅ **Reduce false positives** - Train model to distinguish falls from similar activities
- ✅ **Realistic scenarios** - Common daily activities and exercises
- ✅ **Challenging cases** - Squats, lunges, and push-ups involve going to ground

### File Naming Convention

```
v_ApplyEyeMakeup_g01_c01.avi
v_BodyWeightSquats_g02_c03.avi
v_JumpingJack_g05_c02.avi
...
```

### Example Videos

**BodyWeightSquats:**
```
Frames 1-30:   Person standing
Frames 31-60:  Person squats down (NOT a fall)
Frames 61-90:  Person stands back up
Frames 91-120: Repeat squatting motion
```

**PushUps:**
```
Frames 1-20:   Person standing
Frames 21-40:  Person goes down to push-up position
Frames 41-150: Person doing push-ups (up and down motion)
```

### Statistics

```
Total Videos: 711
├── ApplyEyeMakeup: 101 (14.2%)
├── BodyWeightSquats: 102 (14.3%)
├── JumpingJack: 101 (14.2%)
├── Lunges: 102 (14.3%)
├── MoppingFloor: 101 (14.2%)
├── PullUps: 102 (14.3%)
└── PushUps: 102 (14.3%)

Total Frames: 111,800
All Non-Fall Frames: 111,800 (100%)

Average Frames per Video: 157
Resolution: 320×240
FPS: 25-30
Storage: 281 MB
```

### Citation

```bibtex
@article{soomro2012ucf101,
  title={UCF101: A dataset of 101 human actions classes from videos in the wild},
  author={Soomro, Khurram and Zamir, Amir Roshan and Shah, Mubarak},
  journal={arXiv preprint arXiv:1212.0402},
  year={2012}
}
```

### Download Links

- **Google Drive:** [Download UCF101 Subset](https://drive.google.com/drive/folders/YOUR_UCF101_FOLDER_ID)
- **Original Source:** https://www.crcv.ucf.edu/data/UCF101.php

---

## 🧪 Test Dataset (Custom Videos)

### Overview

We created **15 custom test videos** to evaluate the model on real-world scenarios, including edge cases.

- **Videos:** 15 (9 falls + 6 non-falls)
- **Format:** MP4 video files
- **Frame Rate:** 30 FPS
- **Resolution:** 720p to 1080p
- **Duration:** 3-10 seconds per video
- **Size:** 706 MB
- **Result:** 100% accuracy (15/15 correct)

### Test Videos

#### Falls (9 videos)

1. **nihapass.mp4** - Backward fall (50.23% confidence)
2. **nihafast.mp4** - Fast forward fall (0.80% + Rule 3)
3. **nihacase6.mp4** - Sideways fall (99.57% confidence)
4. **niha.mp4** - Forward fall (99.93% confidence)
5. **2.mp4** - Chair fall (50.23% confidence)
6. **nihaonelast.mp4** - Fainting fall (99.93% confidence)
7. **finalfall.mp4** - Tripping fall (99.57% confidence)
8. **pleasefall.mp4** - Backward fall (95%+ confidence)
9. **03.mp4** - **Critical test:** Very fast fall (0% model confidence + Rule 4)

#### Non-Falls (6 videos)

1. **nihastand.mp4** - Standing still (0.66% confidence)
2. **idle.mp4** - **Critical test:** Idle with movement (filtered by stability)
3. **haha.mp4** - Walking (0.00% confidence)
4. **hehe.mp4** - Sitting down (0.00% confidence)
5. **usinglap.mp4** - Using laptop (0.00% confidence)
6. **kushal.mp4** - Normal activity (0.00% confidence)

### Critical Test Cases

**03.mp4 - Ultra-fast fall:**
- BiLSTM probability: **0%** (too fast for model)
- Detection: **Rule 4** (body_height < -0.15 for 15+ frames)
- Result: ✅ **Correctly detected**
- Why important: Proves rule-based system catches model failures

**idle.mp4 - False positive prevention:**
- BiLSTM probability: **High** (person sitting idle)
- Detection: **Filtered by stability check**
- Result: ✅ **Correctly rejected**
- Why important: Prevents false alarms from idle sitting

### Test Results Summary

```
Total Tests: 15
Correct: 15/15 (100%)

Falls Detected: 9/9 (100%)
├── Model-based: 7/9 (77.8%)
├── Rule-based: 2/9 (22.2%)
└── Hybrid approach: 9/9 (100%)

Non-Falls: 6/6 (100%)
├── Low confidence: 5/6 (83.3%)
├── Stability filtered: 1/6 (16.7%)
└── No false positives: 6/6 (100%)
```

### Download Links

- **Google Drive:** [Download Test Videos](https://drive.google.com/drive/folders/YOUR_TEST_FOLDER_ID)

---

## 📐 Pose Keypoint Format

All videos are processed using **MoveNet Lightning** to extract **17 COCO keypoints** per frame.

### COCO Keypoint Structure

```
17 Keypoints (0-16):
     0: nose
     1: left_eye
     2: right_eye
     3: left_ear
     4: right_ear
     5: left_shoulder
     6: right_shoulder
     7: left_elbow
     8: right_elbow
     9: left_wrist
    10: right_wrist
    11: left_hip
    12: right_hip
    13: left_knee
    14: right_knee
    15: left_ankle
    16: right_ankle
```

### Skeleton Visualization

```
        0 (nose)
       / \
      1   2 (eyes)
     / \ / \
    3   X   4 (ears)
        |
    5---+---6 (shoulders)
    |       |
    7       8 (elbows)
    |       |
    9      10 (wrists)
        |
   11---+---12 (hips)
    |       |
   13      14 (knees)
    |       |
   15      16 (ankles)
```

### Coordinate System

Each keypoint has 3 values: **(y, x, confidence)**

- **y:** Vertical position (0.0 = top, 1.0 = bottom)
- **x:** Horizontal position (0.0 = left, 1.0 = right)
- **confidence:** Detection confidence (0.0 to 1.0)

### Example: Standing Person

```python
{
  'nose': (0.20, 0.50, 0.95),        # Head at top-center
  'left_hip': (0.55, 0.45, 0.92),    # Hip at mid-height
  'right_hip': (0.55, 0.55, 0.93),
  'left_ankle': (0.95, 0.45, 0.88),  # Feet at bottom
  'right_ankle': (0.95, 0.55, 0.89)
}

body_height = hip_y - nose_y = 0.55 - 0.20 = +0.35 (upright)
```

### Example: Fallen Person

```python
{
  'nose': (0.50, 0.60, 0.90),        # Head at mid-height
  'left_hip': (0.45, 0.40, 0.88),    # Hip at similar height
  'right_hip': (0.45, 0.50, 0.87),
  'left_ankle': (0.50, 0.20, 0.85),  # Feet at similar height
  'right_ankle': (0.50, 0.30, 0.84)
}

body_height = hip_y - nose_y = 0.45 - 0.50 = -0.05 (horizontal)
```

---

## 🔄 Data Processing Pipeline

### Step 1: Raw Videos → Keypoint Extraction

```bash
# Extract URFD keypoints
python ml/data/extract_pose_sequences.py \
    --dataset urfd \
    --model lightning \
    --output data/interim/keypoints/

# Extract Le2i keypoints
python ml/data/extract_pose_sequences.py \
    --dataset le2i \
    --model lightning \
    --output data/interim/keypoints/

# Extract UCF101 keypoints
python ml/data/ucf101_extract.py \
    --input data/raw/ucf101_subset/ \
    --output data/interim/keypoints/ \
    --model lightning
```

**Output:** 964 `.npz` files (~9 MB compressed)

### Step 2: Keypoints → Feature Engineering

```bash
# Create 30-frame windows with raw keypoints
python ml/features/create_30frame_raw_keypoints.py \
    --input data/interim/keypoints/ \
    --output data/processed/all_windows_30frame_raw.npz \
    --window-size 30 \
    --stride 10
```

**Output:** `all_windows_30frame_raw.npz` (~20 MB)

### Step 3: Balance Dataset

```bash
# Create balanced version (16% fall / 84% non-fall)
python ml/features/balance_dataset.py \
    --input data/processed/all_windows_30frame_raw.npz \
    --output data/processed/all_windows_30_raw_balanced.npz \
    --fall-ratio 0.16
```

**Output:** `all_windows_30_raw_balanced.npz` (~20 MB)

### Step 4: Train BiLSTM Model

```bash
# Train BiLSTM on balanced dataset
python ml/training/lstm_train_raw_keypoints.py \
    --input data/processed/all_windows_30_raw_balanced.npz \
    --epochs 100 \
    --batch-size 32 \
    --learning-rate 5e-4
```

**Output:** `lstm_raw30_balanced_best.h5` (368 KB)

---

## � Interim Data - Extracted Keypoints

After processing raw videos, we extract pose keypoints and store them as intermediate files. This showcases the extensive preprocessing work done on the datasets.

### Overview

- **Location:** `data/interim/keypoints/`
- **Total Files:** 964 `.npz` files
- **Size:** ~9 MB compressed
- **Format:** NumPy compressed arrays
- **Extraction Model:** MoveNet Lightning (192×192)
- **Processing Time:** 25 minutes 51 seconds
- **Processing Speed:** 126 FPS average
- **Success Rate:** 99.8% (963/964 videos)

### What's Inside Each .npz File

```python
{
    'keypoints': np.array(shape=(T, 17, 3), dtype=float32),
    'label': int,           # 0 = non-fall, 1 = fall
    'fps': float,           # Original video FPS
    'video_name': str       # Source video filename
}
```

**Where:**
- **T:** Number of frames (varies by video)
- **17:** Number of COCO keypoints
- **3:** (y, x, confidence) for each keypoint

### File Breakdown by Dataset

```
URFD Keypoints: 63 files
├── urfd_fall-01-cam0-rgb.npz
├── urfd_fall-02-cam0-rgb.npz
├── ...
├── urfd_adl-01-cam0-rgb.npz
└── urfd_adl-32-cam0-rgb.npz
Size: ~450 KB
Frames: ~9,700

Le2i Keypoints: 190 files
├── le2i_Coffee_room_01_video (1).npz
├── le2i_Coffee_room_01_video (2).npz
├── le2i_Home_01_video (1).npz
├── ...
└── le2i_Office_video (16).npz
Size: ~3.5 MB
Frames: ~75,911

UCF101 Keypoints: 711 files
├── ucf101_ApplyEyeMakeup_v_ApplyEyeMakeup_g01_c01.npz
├── ucf101_BodyWeightSquats_v_BodyWeightSquats_g01_c01.npz
├── ucf101_JumpingJack_v_JumpingJack_g01_c01.npz
├── ...
└── ucf101_PushUps_v_PushUps_g25_c04.npz
Size: ~5 MB
Frames: ~111,800
```

### Extraction Performance Metrics

```
Total Videos Processed: 964
Total Frames Extracted: 197,411
Total Processing Time: 25m 51s

URFD + Le2i:
├── Videos: 253
├── Frames: 85,611
├── Time: 11m 27s
└── Speed: 124.6 FPS

UCF101:
├── Videos: 711
├── Frames: 111,800
├── Time: 14m 24s
└── Speed: 129.4 FPS

Success Rate: 99.8%
├── Successful: 963 videos
└── Failed: 1 video (corrupted file)
```

### Keypoint Quality Statistics

```
Average Keypoints Detected per Frame: 15.3/17 (90%)

Confidence Distribution:
├── High Confidence (>0.5): 13.1/17 (77%)
├── Medium Confidence (0.3-0.5): 2.2/17 (13%)
└── Low Confidence (<0.3): 1.7/17 (10%)

Most Reliable Keypoints:
1. Nose: 98% detection rate
2. Shoulders: 96% detection rate
3. Hips: 95% detection rate
4. Knees: 92% detection rate
5. Elbows: 88% detection rate

Least Reliable Keypoints:
1. Ears: 65% detection rate
2. Eyes: 70% detection rate
3. Ankles: 75% detection rate
```

### Why MoveNet Lightning?

We initially tried **MoveNet Thunder** (256×256, more accurate) but encountered tensor shape errors with 100% failure rate. We switched to **MoveNet Lightning** (192×192, faster) which achieved:

- ✅ **99.8% success rate** (vs 0% with Thunder)
- ✅ **126 FPS processing speed** (real-time capable)
- ✅ **Robust to various resolutions** (320×240 to 1080p)
- ✅ **Good keypoint quality** (90% detection rate)

### How to Load Keypoint Files

```python
import numpy as np

# Load a keypoint file
data = np.load('data/interim/keypoints/urfd_fall-01-cam0-rgb.npz')

keypoints = data['keypoints']  # Shape: (T, 17, 3)
label = data['label']          # 0 or 1
fps = data['fps']              # e.g., 30.0
video_name = str(data['video_name'])

print(f"Video: {video_name}")
print(f"Frames: {keypoints.shape[0]}")
print(f"Label: {'Fall' if label == 1 else 'Non-Fall'}")
print(f"FPS: {fps}")

# Extract specific keypoints
nose = keypoints[:, 0, :]      # Nose over time
left_hip = keypoints[:, 11, :]  # Left hip over time
right_hip = keypoints[:, 12, :] # Right hip over time

# Calculate body height over time
hip_center_y = (left_hip[:, 0] + right_hip[:, 0]) / 2
nose_y = nose[:, 0]
body_height = hip_center_y - nose_y  # Positive = upright, negative = fallen
```

### Verification

All 964 keypoint files passed 100% integrity checks:

```bash
python scripts/verify_extraction_integrity.py \
    --input data/interim/keypoints/ \
    --verbose

# Output:
# ✅ Total Files: 964
# ✅ Valid Files: 964/964 (100%)
# ✅ Shape Check: 964/964 ✅
# ✅ Label Check: 964/964 ✅
# ✅ FPS Check: 964/964 ✅
# ✅ Confidence Range: 964/964 ✅
# ✅ Coordinate Range: 964/964 ✅
```

### GitHub Repository

These keypoint files are **NOT in GitHub** (excluded by `.gitignore`) but can be regenerated using:

```bash
python ml/data/extract_pose_sequences.py --dataset urfd
python ml/data/extract_pose_sequences.py --dataset le2i
python ml/data/ucf101_extract.py
```

**Why not in GitHub?**
- 964 files would clutter the repository
- Can be regenerated in ~26 minutes
- Raw videos are the source of truth

**Available in Google Drive:** Included in the full data folder upload

---

## 📦 Processed Data - Training-Ready Datasets

After extracting keypoints, we create temporal windows and engineer features to prepare data for LSTM training. This section showcases the final datasets used for model training.

### Overview

- **Location:** `data/processed/`
- **Total Files:** 12 dataset variants
- **Size:** ~50 MB total
- **Format:** NumPy compressed arrays (.npz)
- **Windows Generated:** ~15,000 windows
- **Window Size:** 30 frames (1 second at 30 FPS)
- **Stride:** 10 frames (0.33 seconds overlap)

### Main Training Dataset ⭐

**File:** `all_windows_30frame_raw.npz` (~20 MB)

This is the **primary dataset** used for training the final BiLSTM model.

```python
{
    'X': np.array(shape=(N, 30, 34), dtype=float32),
    'y': np.array(shape=(N,), dtype=int),
    'video_names': list of str,
    'window_indices': list of int
}
```

**Details:**
- **N:** ~15,000 windows
- **30:** Frames per window (1 second)
- **34:** Features per frame (17 keypoints × 2 coordinates)
- **Labels:** 0 = non-fall, 1 = fall
- **Class Distribution:** ~16% fall, ~84% non-fall

**Feature Structure (34 values per frame):**
```
[y0, x0, y1, x1, y2, x2, ..., y16, x16]

Where:
- y0, x0 = nose (keypoint 0)
- y1, x1 = left_eye (keypoint 1)
- y2, x2 = right_eye (keypoint 2)
- ...
- y16, x16 = right_ankle (keypoint 16)
```

### Dataset Variants

We created **12 different processed datasets** for experimentation:

#### 1. **all_windows_30frame_raw.npz** (Main)
- Raw keypoint coordinates
- 30 frames per window
- Input shape: (30, 34)
- Used for final model

#### 2. **all_windows_30_raw_balanced.npz** (Balanced)
- Balanced 16/84 fall/non-fall ratio
- Same as main but with realistic class distribution
- Used for final training

#### 3. **all_windows_30_raw_balanced_hnm.npz** (Hard Negative Mining)
- Includes challenging non-fall examples
- Reduces false positives
- Improves model robustness

#### 4. **all_windows_30_physics5.npz** (Physics Features)
- 5 physics-based features per frame:
  1. Body height (hip_y - nose_y)
  2. Hip velocity
  3. Body orientation angle
  4. Center of mass position
  5. Keypoint spread (bounding box area)
- Input shape: (30, 5)
- Experimental model

#### 5. **all_windows_enhanced.npz** (Enhanced Features)
- 10 engineered features per frame:
  1. Body height
  2. Hip velocity
  3. Body orientation
  4. Center of mass
  5. Keypoint spread
  6. Head velocity
  7. Limb angles
  8. Pose confidence
  9. Bounding box area
  10. Vertical acceleration
- Input shape: (30, 10)
- Week 3 experiments

#### 6. **all_windows_60frame.npz** (Longer Context)
- 60 frames per window (2 seconds)
- Input shape: (60, 34)
- Experimental - longer temporal context

#### 7-9. **Dataset-Specific Files**
- `urfd_windows.npz` - URFD only (~1,000 windows)
- `le2i_windows.npz` - Le2i only (~3,000 windows)
- `ucf101_windows.npz` - UCF101 only (~11,000 windows)
- Used for ablation studies

#### 10-12. **Other Variants**
- `all_windows_full.npz` - Full feature set
- `all_windows_v2.npz` - Version 2 features
- `all_windows.npz` - Original version

### Window Generation Process

```
Source: 964 videos, 197,411 frames

Step 1: Sliding Window
├── Window Size: 30 frames (1 second)
├── Stride: 10 frames (0.33 seconds)
└── Overlap: 66.7%

Step 2: Quality Filtering
├── Minimum Keypoints: 30% per frame
├── Minimum Frames: 30 consecutive frames
└── Filtered Out: ~5% of potential windows

Step 3: Class Balancing
├── Original: 17.6% fall / 82.4% non-fall
├── Balanced: 16% fall / 84% non-fall
└── Method: Random undersampling of non-falls

Result: ~15,000 high-quality windows
```

### Statistics

```
Total Windows: ~15,000
├── Fall Windows: ~2,400 (16%)
└── Non-Fall Windows: ~12,600 (84%)

Source Distribution:
├── URFD: ~1,000 windows (6.7%)
├── Le2i: ~3,000 windows (20%)
└── UCF101: ~11,000 windows (73.3%)

Input Shape: (30, 34)
├── 30 frames (1 second at 30 FPS)
└── 34 values per frame

Storage:
├── Main Dataset: ~20 MB
├── All Variants: ~50 MB
└── Compressed: NumPy .npz format
```

### How to Load Processed Data

```python
import numpy as np
from sklearn.model_selection import train_test_split

# Load main dataset
data = np.load('data/processed/all_windows_30frame_raw.npz')
X = data['X']  # Shape: (N, 30, 34)
y = data['y']  # Shape: (N,)

print(f"Total windows: {X.shape[0]}")
print(f"Fall windows: {np.sum(y == 1)} ({np.mean(y) * 100:.1f}%)")
print(f"Non-fall windows: {np.sum(y == 0)} ({(1 - np.mean(y)) * 100:.1f}%)")

# Train/Val/Test split (80/10/10)
X_train, X_temp, y_train, y_temp = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
X_val, X_test, y_val, y_test = train_test_split(
    X_temp, y_temp, test_size=0.5, random_state=42, stratify=y_temp
)

print(f"Train: {X_train.shape[0]} windows")
print(f"Val: {X_val.shape[0]} windows")
print(f"Test: {X_test.shape[0]} windows")
```

### GitHub Repository

These processed files **ARE in GitHub** (small, ~50 MB total):

```bash
# View processed files
ls -lh data/processed/

# Output:
# all_windows_30frame_raw.npz              20M
# all_windows_30_raw_balanced.npz          20M
# all_windows_30_physics5.npz              5M
# all_windows_enhanced.npz                 8M
# ...
```

**Why in GitHub?**
- ✅ Small size (~50 MB total)
- ✅ Ready to use for training
- ✅ No regeneration needed
- ✅ Reproducible results

**Also available in Google Drive:** Included in full data folder upload

---

## �📊 Final Dataset Statistics

### Complete Training Dataset

```
Total Videos: 964
├── URFD: 63 (6.5%)
├── Le2i: 190 (19.7%)
└── UCF101: 711 (73.8%)

Total Frames: 197,411
├── Fall Frames: 34,801 (17.6%)
└── Non-Fall Frames: 162,610 (82.4%)

Windows Generated: ~15,000
├── Window Size: 30 frames (1 second at 30 FPS)
├── Stride: 10 frames (0.33 seconds overlap)
├── Fall Windows: ~2,400 (16%)
└── Non-Fall Windows: ~12,600 (84%)

Input Shape: (30, 34)
├── 30 frames per window
└── 34 values per frame (17 keypoints × 2 coordinates)

Storage:
├── Raw Videos: ~24 GB
├── Keypoint Files: ~9 MB
├── Processed Windows: ~50 MB
└── Total: ~24.1 GB
```

### Class Balance Strategy

We maintain a **16% fall / 84% non-fall** ratio because:

1. ✅ **Realistic:** Matches real-world fall frequency
2. ✅ **Prevents bias:** Model doesn't always predict "non-fall"
3. ✅ **Improves metrics:** Better precision/recall balance
4. ✅ **Focal loss:** Handles imbalance during training

---

## 📥 How to Download and Use

### Step 1: Download from Google Drive

Click the Google Drive links above to download:
- URFD dataset (7.4 GB)
- Le2i dataset (16 GB)
- UCF101 subset (281 MB)
- Test videos (706 MB)

### Step 2: Extract to Project Directory

```bash
# Extract to data/raw/
data/raw/
├── urfd/
│   ├── fall-01-cam0-rgb/
│   ├── fall-02-cam0-rgb/
│   └── ...
├── le2i/
│   ├── Coffee_room_01/
│   ├── Home_01/
│   └── ...
└── ucf101_subset/
    ├── ApplyEyeMakeup/
    ├── BodyWeightSquats/
    └── ...
```

### Step 3: Verify Dataset Integrity

```bash
# Validate all datasets
python scripts/validate_and_cleanup_datasets.py \
    --data-dir data/raw/ \
    --verbose

# Expected output:
# ✅ URFD: 63/63 videos valid
# ✅ Le2i: 190/190 videos valid
# ✅ UCF101: 711/711 videos valid
```

### Step 4: Extract Keypoints

```bash
# Extract keypoints from all datasets
python ml/data/extract_pose_sequences.py --dataset urfd
python ml/data/extract_pose_sequences.py --dataset le2i
python ml/data/ucf101_extract.py
```

### Step 5: Create Training Dataset

```bash
# Create 30-frame windows
python ml/features/create_30frame_raw_keypoints.py

# Balance dataset
python ml/features/balance_dataset.py
```

---

## 🎓 Dataset Citations

If you use these datasets, please cite:

### URFD
```bibtex
@article{kwolek2014human,
  title={Human fall detection on embedded platform using depth maps and wireless accelerometer},
  author={Kwolek, Bogdan and Kepski, Michal},
  journal={Computer methods and programs in biomedicine},
  volume={117}, number={3}, pages={489--501}, year={2014}
}
```

### Le2i
```bibtex
@inproceedings{charfi2012definition,
  title={Definition and performance evaluation of a robust SVM based fall detection solution},
  author={Charfi, Imen and Miteran, Johel and Dubois, J{\'e}r{\^o}me and Atri, Mohamed and Tourki, Rached},
  booktitle={2012 Eighth International Conference on Signal Image Technology and Internet Based Systems},
  pages={218--224}, year={2012}
}
```

### UCF101
```bibtex
@article{soomro2012ucf101,
  title={UCF101: A dataset of 101 human actions classes from videos in the wild},
  author={Soomro, Khurram and Zamir, Amir Roshan and Shah, Mubarak},
  journal={arXiv preprint arXiv:1212.0402}, year={2012}
}
```

---

## 📚 Additional Resources

- **GitHub Repository:** https://github.com/nikhilc523/mobile-vision-training
- **Project README:** [README.md](https://github.com/nikhilc523/mobile-vision-training/blob/main/README.md)
- **Weekly Reports:** [docs/weekly_reports/](https://github.com/nikhilc523/mobile-vision-training/tree/main/docs/weekly_reports)
- **Dataset Notes:** [data/raw/README.md](https://github.com/nikhilc523/mobile-vision-training/blob/main/data/raw/README.md)

---

**Last Updated:** December 2024
**Contact:** Nikhil Chowdary - nikhilc523@users.noreply.github.com


