# ⚽ Liverpool Players Attendance System

> A computer vision system that automatically tracks Liverpool FC player attendance by detecting and recognizing faces from Anfield arrival footage.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)
![face_recognition](https://img.shields.io/badge/face__recognition-dlib-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Export-150458?logo=pandas&logoColor=white)

---

## 📖 Overview

This project uses **face recognition** to automatically detect and identify Liverpool FC players as they arrive at Anfield. The system processes video footage of player arrivals, matches detected faces against a pre-built encoding database, and generates an attendance report in Excel format.

### Key Features

- 🎥 **Video-based detection** — Processes arrival footage frame-by-frame
- 🧠 **Face encoding & matching** — Uses `face_recognition` (dlib) with a tolerance of `0.5` for accurate identification
- 📊 **Excel attendance report** — Exports a clean `Attendance_Report.xlsx` with ✅/❌ status per player
- 🎬 **Annotated output video** — Produces a video with bounding boxes and player name labels
- ⚡ **Performance optimization** — Only processes every 5th frame and stops recognition once all known players are accounted for

---

## 🏗️ Architecture

```
Liverpool Players Attendance/
│
├── images/                        # Training images (one subfolder per player)
│   ├── Alisson/
│   ├── Arnold/
│   ├── Chiesa/
│   ├── Cody Gakpo/
│   ├── Conor Bradley/
│   ├── Curtis Jones/
│   ├── Ekitike/
│   ├── Florian Wirtz/
│   ├── Harvey Elliott/
│   ├── Ibrahima Konaté/
│   ├── Isak/
│   ├── Jarell Quansah/
│   ├── Kostas Tsimikas/
│   ├── Mac Allister/
│   ├── Mamardashvili/
│   ├── Robertson/
│   ├── Szoboszlai/
│   ├── Wataru Endo/
│   ├── bajcetic/
│   └── gravenberch/
│
├── Attendance.ipynb               # Main notebook (encoding + attendance pipeline)
├── encodings.pkl                  # Serialized face encodings (auto-generated)
├── Anfield arrivals.mp4           # Input video of player arrivals
├── videop output.mp4              # Annotated output video (auto-generated)
├── Attendance_Report.xlsx         # Final attendance report (auto-generated)
├── attendance_system_architecture.png
└── README.md
```

---

## ⚙️ How It Works

The system operates in **two stages**:

### Stage 1 — Encoding (Training)

1. Iterates through the `images/` directory, where each subfolder is named after a player.
2. Reads every image in each player's folder using OpenCV.
3. Computes a 128-dimensional face encoding for each image via `face_recognition`.
4. Serializes all encodings and associated names to `encodings.pkl`.

### Stage 2 — Attendance Recognition

1. Opens the input video (`Anfield arrivals.mp4`).
2. Every 5th frame, detects faces and computes their encodings.
3. Compares each detected face against the stored encodings (tolerance = `0.5`).
4. Marks recognized players as **attended**.
5. Draws bounding boxes (🟩 known / 🟥 unknown) and labels on each frame.
6. Writes the annotated frames to a new output video.
7. Once all known players have been identified, face detection is skipped for remaining frames.
8. Generates an Excel report listing each player and their attendance status.

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+**
- **CMake** and **dlib** (required by `face_recognition`)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Liverpool-Players-Attendance.git
   cd Liverpool-Players-Attendance
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate    # Linux / macOS
   venv\Scripts\activate       # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install opencv-python face_recognition numpy pandas openpyxl
   ```

### Usage

1. **Prepare training images** — Place player face images in `images/<Player Name>/`.
2. **Open `Attendance.ipynb`** in Jupyter Notebook or VS Code.
3. **Run all cells** — The notebook will:
   - Encode faces → `encodings.pkl`
   - Process the arrival video → annotated `videop output.mp4`
   - Generate → `Attendance_Report.xlsx`

---

## 📋 Tracked Players (20)

| #  | Player             | #  | Player            |
|----|--------------------|----|--------------------|
| 1  | Alisson            | 11 | Isak               |
| 2  | Arnold             | 12 | Jarell Quansah     |
| 3  | Bajcetic           | 13 | Kostas Tsimikas    |
| 4  | Chiesa             | 14 | Mac Allister       |
| 5  | Cody Gakpo         | 15 | Mamardashvili      |
| 6  | Conor Bradley      | 16 | Robertson          |
| 7  | Curtis Jones       | 17 | Szoboszlai         |
| 8  | Ekitike            | 18 | Wataru Endo        |
| 9  | Florian Wirtz      | 19 | Gravenberch        |
| 10 | Harvey Elliott     | 20 |                    |

---

## 📦 Dependencies

| Package            | Purpose                          |
|--------------------|----------------------------------|
| `opencv-python`    | Video I/O and image processing   |
| `face_recognition` | Face detection and encoding      |
| `dlib`             | Underlying face model (HOG/CNN)  |
| `numpy`            | Array operations                 |
| `pandas`           | DataFrame and Excel export       |
| `openpyxl`         | `.xlsx` file writing             |
| `pickle` (stdlib)  | Encoding serialization           |

---

## 📄 Output Examples

### Attendance Report (`Attendance_Report.xlsx`)

| Player          | Attendance |
|-----------------|------------|
| Alisson         | ✅         |
| Arnold          | ✅         |
| Bajcetic        | ❌         |
| Chiesa          | ✅         |
| ...             | ...        |

### Annotated Video

The output video overlays bounding boxes and names on each frame:
- 🟩 **Green box** — Recognized player
- 🟥 **Red box** — Unknown face

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is for educational and personal use. All player images and video footage are used for demonstration purposes only.

---

<p align="center">
  <b>You'll Never Walk Alone</b> 🔴
</p>
