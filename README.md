# 🛡️ Smart Wearables Detection System

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![YOLOv5](https://img.shields.io/badge/YOLOv5-6.0+-red.svg)](https://github.com/ultralytics/yolov5)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.5+-green.svg)](https://opencv.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-1.9+-orange.svg)](https://pytorch.org/)

> **Bachelor's Capstone Project** | Christ University, Bangalore | March 2024

An intelligent real-time multi-object detection system for automated safety compliance monitoring in educational institutions and workplaces. Detects face masks, helmets, and ID cards to enforce safety protocols during the COVID-19 pandemic and beyond.

---

## 📋 Project Information

**Title:** Smart Wearables Detection System

**Institution:** Christ University - School of Engineering and Technology, Bangalore

**Department:** Computer Science and Engineering (AI/ML Specialization)

**Team:**
- **Yogesh Kumar S** (2062040) - Coding, Implementation, Data Analysis
- Shourya Tarafdar (2062036) - Coding, Implementation, Data Analysis
- Merla Ganesh Reddy (2062030) -  Testing, Research

**Supervisor:** Dr. Diana Jeba Jingle I (Associate Professor, CSE)

**Completion Date:** March 2024

---

## 🎯 Project Overview

This comprehensive detection system addresses three critical safety aspects in educational and workplace environments:

### Key Objectives

1. **Face Mask Detection** - Enforce COVID-19 safety protocols and prevent viral transmission
2. **Helmet Detection** - Ensure rider safety for individuals entering premises
3. **ID Card Detection** - Verify student/staff identity and control access to facilities

### Problem Statement

Educational institutions face challenges in simultaneously monitoring compliance with multiple safety protocols. Traditional manual monitoring is:
- Time-consuming and prone to errors
- Resource-intensive requiring constant personnel
- Inconsistent across different campus areas
- Unable to provide real-time alerts

This system automates compliance monitoring with minimal human intervention.

---

## 🔬 Technical Architecture

### System Pipeline

```
Video Input (Webcam/RTSP Stream)
    ↓
Frame Capture & Preprocessing (OpenCV)
    ↓
Object Detection (YOLOv5)
    ↓
Feature Extraction (CNN)
    ↓
Classification & Localization
    ↓
Non-Maximum Suppression (NMS)
    ↓
Real-Time Alerts + Logging
```

### Technology Stack

- **Deep Learning Framework:** PyTorch 1.9+
- **Object Detection:** YOLOv5 (You Only Look Once)
- **Computer Vision:** OpenCV-Python 4.5+
- **Image Processing:** Matplotlib, NumPy
- **Face Detection:** Haar Cascade Classifiers
- **Annotation Tool:** LabelImg
- **Language:** Python 3.8+

---

## 📊 Performance Metrics

### Detection Accuracy

| Component | Precision | Recall | F1-Score | Accuracy |
|-----------|-----------|--------|----------|----------|
| **Face Mask Detection** | 0.85 | 0.90 | 0.87 | 85% |
| **Helmet Detection** | 0.87 | 0.85 | 0.86 | 89% |
| **ID Card Detection** | 0.92 | 0.88 | 0.90 | 92% |

### System Performance

- **Processing Speed:** 30+ FPS (frames per second)
- **Inference Time:** <35ms per frame
- **Real-Time Capability:** ✅ Yes
- **Multi-Object Detection:** ✅ Simultaneous
- **Average Processing Time:** 0.2 seconds per frame

---

## 🛠️ Implementation Details

### Dataset Preparation

**Face Mask Dataset:**
- 5000+ annotated images
- Classes: "Mask", "No Mask"
- Variations: Different lighting, angles, occlusions

**Helmet Dataset:**
- 3000+ annotated images
- Classes: "Helmet", "No Helmet"
- Scenarios: Various helmet types, riders

**ID Card Dataset:**
- 2000+ annotated images
- Various ID card formats and orientations

**Annotation Tool:** LabelImg for bounding box annotation

**Data Augmentation Techniques:**
- Rotation (±15 degrees)
- Horizontal flipping
- Brightness adjustment
- Scaling variations

### Model Training

**YOLOv5 Configuration:**
- Architecture: YOLOv5s (small) / YOLOv5m (medium)
- Training Split: 70% train, 30% test
- Batch Size: 16
- Epochs: 100
- Image Size: 640x640
- Optimizer: Adam (lr=0.001)
- Loss Functions: Object localization + classification loss

**CNN Configuration:**
- Pre-trained model for face mask detection
- Input Size: 32x32 pixels
- Grayscale preprocessing
- Histogram equalization
- Normalization: /255

**Transfer Learning:**
- Fine-tuned pre-trained YOLOv5 on custom datasets
- Achieved faster convergence and better accuracy

---

## 🚀 Installation & Setup

### Prerequisites

```bash
Python 3.8+
CUDA (optional, for GPU acceleration)
Webcam or RTSP camera stream
```

### Step 1: Clone Repository

```bash
git clone https://github.com/Yogesh-root/smart-wearables-detection.git
cd smart-wearables-detection
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt:**
```
torch>=1.9.0
torchvision>=0.10.0
opencv-python>=4.5.0
numpy>=1.19.0
matplotlib>=3.3.0
Pillow>=8.0.0
PyYAML>=5.4.0
scipy>=1.5.0
keras>=2.6.0
pyqt5>=5.15.0
lxml>=4.6.0
```

### Step 3: Download YOLOv5

```bash
git clone https://github.com/ultralytics/yolov5
cd yolov5
pip install -r requirements.txt
cd ..
```

### Step 4: Download Pre-trained Weights

Place model weights in the `models/` directory:
- `yolov5/exp/last4.pt` (Helmet/ID detection)
- `Model.h5` (Face mask detection)

---

## 💻 Usage

### 1. Real-Time Detection (Webcam)

**YOLOv5 Detection (Helmet & ID Card):**
```bash
python detect.py --weights yolov5/exp/last4.pt --source 0 --conf-thres 0.25
```

**Face Mask Detection:**
```bash
python maskdet.py
```

### 2. Video File Detection

```bash
python detect.py --weights yolov5/exp/last4.pt --source path/to/video.mp4
```

### 3. Image Detection

```bash
python detect.py --weights yolov5/exp/last4.pt --source path/to/image.jpg
```

### 4. Record Video with Detection

```bash
jupyter notebook VideoRecording.ipynb
```

**Keyboard Controls:**
- `Enter` - Start/Stop recording
- `Space` - Pause/Resume recording
- `q` or `Q` - Quit and save
- `f` or `F` - Save current frame

### 5. Train Custom Model

```bash
python train.py --data custom_data.yaml --weights yolov5s.pt --epochs 100 --batch-size 16
```

### 6. Annotate Custom Dataset

```bash
cd labelImg
python labelImg.py
```

---

## 📁 Project Structure

```
smart-wearables-detection/
├── models/
│   ├── yolov5_model.py          # YOLOv5 architecture
│   ├── Model.h5                 # Face mask CNN model
│   └── last4.pt                 # Trained YOLOv5 weights
├── yolov5/                      # YOLOv5 framework
│   ├── train.py
│   ├── detect.py
│   ├── models/
│   └── utils/
├── labelImg/                    # Annotation tool
│   ├── labelImg.py
│   └── libs/
├── data/
│   ├── images/                  # Training images
│   ├── labels/                  # YOLO format annotations
│   └── custom_data.yaml         # Dataset configuration
├── notebooks/
│   ├── VideoRecording.ipynb     # Video recording interface
│   └── detection.ipynb          # Detection experiments
├── utils/
│   ├── preprocessing.py         # Image preprocessing
│   └── visualization.py         # Result visualization
├── haarcascade_frontalface_default.xml  # Face detection
├── maskdet.py                   # Face mask detection script
├── train.py                     # YOLOv5 training script
├── detect.py                    # YOLOv5 detection script
├── requirements.txt             # Dependencies
└── README.md                    # This file
```

---

## 🎨 Key Features

### 1. Multi-Object Detection
- Simultaneous detection of masks, helmets, and ID cards
- Real-time processing at 30+ FPS
- Bounding box visualization with confidence scores

### 2. Robust Performance
- Works across diverse lighting conditions
- Handles occlusions and varying orientations
- Adapts to different camera angles

### 3. Real-Time Alerts
- Instant notifications for non-compliance
- Confidence threshold customization
- Logging and snapshot capture

### 4. Easy Integration
- REST API compatible (Flask)
- Can integrate with existing security systems
- Supports multiple camera streams

### 5. User-Friendly Interface
- Simple keyboard controls
- Real-time visualization
- CSV export for compliance reports

---

## 📈 Results & Analysis

### Confusion Matrix Insights

**Face Mask Detection:**
- High precision (0.85) with minimal false positives
- Strong recall (0.90) catching most non-compliance cases
- Reliable performance across different face angles

**Helmet Detection:**
- Accuracy of 89% in varied conditions
- Successfully handles different helmet types
- Robust to partial occlusions

**ID Card Detection:**
- Highest precision (0.92) among all classes
- Works with various ID card formats
- Reliable verification under different lighting

### Real-World Testing

- **Deployment:** Christ University entrance gates and parking areas
- **Duration:** 3 months testing phase
- **Performance:** Consistent 30 FPS with minimal false positives
- **Impact:** 70% reduction in manual monitoring effort

---

## 🔮 Future Enhancements

### Immediate Improvements
- [ ] **Algorithm Optimization** - Faster inference with model quantization
- [ ] **Enhanced Feature Extraction** - Multi-scale detection for distant objects
- [ ] **Mobile Deployment** - Android/iOS app using TensorFlow Lite

### Advanced Features
- [ ] **Cloud Integration** - AWS/Azure for scalable deployment
- [ ] **Multi-Camera Support** - Synchronized detection across campus
- [ ] **Analytics Dashboard** - Real-time compliance statistics
- [ ] **Alert Customization** - Configurable notification rules (SMS, email)
- [ ] **Integration APIs** - HRMS, Access Control, PACS systems

### Research Directions
- [ ] **Improved Accuracy** - Ensemble methods and advanced architectures
- [ ] **Edge Computing** - On-device processing for privacy
- [ ] **3D Detection** - Depth sensors for improved accuracy
- [ ] **Behavioral Analysis** - Pattern detection for security insights

---

## 📊 Cost Estimation

### Hardware Costs
- **Cameras:** ₹5,000 - ₹15,000 per unit (1080p)
- **Processing Unit:** ₹30,000 - ₹80,000 (GPU recommended)
- **Sensors:** ₹2,000 - ₹10,000 (optional depth sensors)

### Software Costs
- **Development Tools:** Free (Python, PyTorch, OpenCV)
- **Operating System:** Free (Linux) or ₹10,000 (Windows Pro)
- **Cloud Services:** ₹2,000 - ₹10,000/month (optional)

### Total Estimated Cost
**Basic Setup:** ₹40,000 - ₹1,00,000  
**Enterprise Setup:** ₹1,50,000 - ₹3,00,000

---

## 📚 Research & References

This project builds upon extensive literature review and state-of-the-art techniques:

### Key Technologies Referenced
1. **YOLOv5** - Ultralytics object detection framework
2. **CNNs** - Convolutional Neural Networks for image classification
3. **OpenCV** - Computer vision and image processing
4. **Transfer Learning** - Pre-trained models for faster convergence

### Academic Citations
- YOLO: Real-time object detection (Redmon et al.)
- Deep Learning for Computer Vision (LeCun et al.)
- Face Detection with Haar Cascades (Viola-Jones)

---

## 🎓 Academic Acknowledgments

### Project Guidance
- **Dr. Diana Jeba Jingle I** - Project Supervisor, Associate Professor, CSE
- **Dr. Mary Anita EA** - Associate Dean & HoD, Department of CSE
- **Dr. Iven Jose** - Dean, School of Engineering and Technology

### Institution
**Christ (Deemed to be University)**  
School of Engineering and Technology  
Kumbalgodu, Bangalore - 560 074  
Karnataka, India

We thank the university for providing research infrastructure, computational resources, and support throughout this project.

---

## 🏆 Project Achievements

✅ **Successfully Defended** - Bachelor's Thesis Project (March 2024)  
✅ **85%+ Accuracy** - Across all three detection modules  
✅ **Real-Time Performance** - 30+ FPS processing  
✅ **Practical Deployment** - Tested in real campus environment  
✅ **Complete Documentation** - 60+ page thesis with full code  
✅ **Robust System** - Works across diverse conditions  

---

## 👥 Team & Contributions

### Yogesh Kumar S
- Coding and implementation of YOLOv5 detection
- Data analysis and model evaluation
- Helmet detection module development
- System integration and testing

### Shourya Tarafdar
- Implementation and coding support
- Dataset annotation and preparation
- ID Card detection module development
- Model training assistance

### Merla Ganesh Reddy
- Data analysis and visualization
- Face mask detection module development
- Literature survey and documentation
- Testing and validation

---

## 📧 Contact

**Yogesh Kumar S**  
AI/ML Engineer | Published Researcher | M.Tech CSE @ VIT

📧 mail.syogeshk@gmail.com  

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Christ University for research support and infrastructure
- Ultralytics for YOLOv5 framework
- OpenCV community for computer vision tools
- PyTorch team for deep learning framework
- COVID-19 frontline workers who inspired this safety initiative

---

## ⭐ Star This Repository!

If you find this project useful for your research or learning:
- ⭐ Star this repository
- 🔄 Share with your network
- 🐛 Report issues or suggest features
- 🤝 Contribute to the codebase
- 📖 Cite in your academic work

---

**Keywords:** Computer Vision, YOLOv5, Object Detection, OpenCV, PyTorch, Face Mask Detection, Helmet Detection, ID Card Detection, Safety Compliance, COVID-19, Real-time Detection, Deep Learning, CNN, Image Processing, Bachelor Thesis, Christ University

---

**Made with ❤️ for a safer campus environment**
