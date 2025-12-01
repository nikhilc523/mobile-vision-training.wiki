# DATA - Training Datasets

This page provides a comprehensive overview of all datasets used to train the fall detection model, including examples, statistics, and download links.

---

## 📊 Dataset Overview

Our fall detection model was trained on **three major public datasets** totaling **964 videos** and **197,411 frames**:

| Dataset | Size | Videos | Falls | Non-Falls | Frames | Google Drive |
|---------|------|--------|-------|-----------|--------|--------------|
| **URFD** | 7.4 GB | 63 | 31 | 32 | 9,700 | [Download URFD](https://drive.google.com/drive/folders/YOUR_URFD_FOLDER_ID) |
| **Le2i** | 16 GB | 190 | 95 | 95 | 75,911 | [Download Le2i](https://drive.google.com/drive/folders/YOUR_LE2I_FOLDER_ID) |
| **UCF101 Subset** | 281 MB | 711 | 0 | 711 | 111,800 | [Download UCF101](https://drive.google.com/drive/folders/YOUR_UCF101_FOLDER_ID) |
| **Test Videos** | 706 MB | 15 | 9 | 6 | 450 | [Download Test](https://drive.google.com/drive/folders/YOUR_TEST_FOLDER_ID) |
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

## 📊 Final Dataset Statistics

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



