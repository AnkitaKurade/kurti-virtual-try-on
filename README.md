# Virtual Dressing Room – Kurti Try-On | A'lorea

## 📌 Project Overview

**A'lorea – Virtual Dressing Room in Online Shopping Applications** is a computer vision-based project designed to enhance the online shopping experience through virtual try-on technology.

This project is an extension of our mini-project, where we implemented virtual try-on features for lipstick, eyeliner, jewellery and T-shirts.

In our major project, we extended the system to support **traditional Indian wear, particularly Kurtis**, by developing a custom dataset and exploring computer vision techniques for human parsing, cloth segmentation, pose estimation and garment alignment.

The project aims to make virtual fashion experiences more inclusive by addressing the limited representation of Indian ethnic wear in existing virtual try-on datasets.

## ✨ Key Features

- Virtual Kurti Try-On
- Kurti Collection and Selection
- User Image Upload
- Human Body Region Parsing
- Cloth Segmentation and Mask Generation
- Pose Estimation
- Apparel Landmark Detection
- Garment Warping and Alignment
- Interactive Web Interface
- User Login and Profile Pages
- Try-On Instructions and Help Section

## 🧠 Project Methodology

The Kurti virtual try-on system was developed through the following stages:

### 1. Dataset Collection

- Collected images of individuals with appropriate consent.
- Created a custom dataset representing Indian clothing styles.
- Used synthetic images to increase dataset diversity.
- Organized person images and garment images separately.

### 2. Human Parsing

- Used human parsing to identify different body regions.
- Explored existing datasets such as ATR and VITON-HD.
- Developed a custom human parsing dataset with nine body-region classes.
- Used U-Net-based segmentation for body-region identification.

### 3. Cloth Segmentation

- Generated cloth masks to distinguish the garment from its background.
- Developed segmentation for background and garment regions.
- Used the resulting masks to support garment placement.

### 4. Apparel-Oriented Keypoint Detection

- Annotated 19 important body keypoints.
- Focused on body regions relevant to garment fitting and alignment.
- Prepared annotations for apparel-oriented landmark detection.

### 5. Apparel Landmark Detection

- Annotated 19 keypoints on garment images.
- Identified structural garment points such as shoulders, neckline, sleeves, waist and hip regions.
- Used these landmarks to support garment alignment.

### 6. Garment Warping and Virtual Try-On

- Combined outputs from human parsing, cloth segmentation and landmark detection.
- Created an agnostic representation of the person's upper body.
- Applied Thin Plate Spline (TPS) transformation for garment warping.
- Used inpainting techniques to improve visual continuity and handle occlusions.
- Generated the final virtual Kurti try-on output.

## 🎥 Project Demo – A'lorea Virtual Dressing Room

Watch the complete walkthrough of our Virtual Dressing Room platform.

The video demonstrates:

1. **Website Tour:** Home, About, Contact, Help and User Profile pages.
2. **User Authentication:** Login and Sign-up pages.
3. **Kurti Collection:** Browsing and selecting Kurtis.
4. **Try-On Instructions:** Understanding how to use the virtual try-on feature.
5. **Virtual Kurti Try-On:** Uploading a person image, selecting a Kurti and demonstrating the final try-on output.


## 🎥 Project Demo – A'lorea Virtual Dressing Room

Watch the complete walkthrough of our Virtual Dressing Room platform, including the website pages, Kurti collection, instructions and final virtual Kurti try-on demonstration.

### ▶️ Complete Project Walkthrough

[![A'lorea Virtual Dressing Room – Kurti Try-On](https://img.youtube.com/vi/KJ9iN70NiZQ/hqdefault.jpg)](https://www.youtube.com/watch?v=KJ9iN70NiZQ)

[Watch the complete project demonstration on YouTube](https://www.youtube.com/watch?v=KJ9iN70NiZQ)

## 🛠️ Technologies and Techniques

- Python
- OpenCV
- Computer Vision
- Convolutional Neural Networks (CNN)
- U-Net Architecture
- MediaPipe / BlazePose
- Human Parsing
- Image Segmentation
- LabelMe Annotation Tool
- Thin Plate Spline (TPS) Transformation
- Image Inpainting

## 📄 Research Publication

Our project work also involved research on virtual try-on methodologies and dataset effectiveness.

**IEEE Xplore Publication:**

[Read the published research paper](https://ieeexplore.ieee.org/document/10760520)

## 👩‍💻 Project Team

**Ankita Kurade**

**Joylin Nadar**

## 🎓 Project Guides

- Prof. Merrin Mary Solomon
- Prof. Aarti Dharmani

## 💡 Learning Outcomes

- Practical experience in computer vision and image processing.
- Understanding human parsing and pose estimation.
- Experience in custom dataset collection and annotation.
- Understanding garment segmentation, landmark detection and image warping.
- Experience in integrating computer vision concepts into a virtual try-on application.
- Teamwork, research, experimentation and iterative development.

## 🚀 Future Scope

- Support for more Indian ethnic wear, including sarees and other traditional garments.
- Improved garment alignment and realistic fabric draping.
- Enhanced size recommendation based on body measurements.
- Multiple-angle virtual try-on.
- Real-time augmented reality try-on.
- Improved performance and scalability.

## 📌 Repository Scope

This repository serves as a **project showcase and documentation space** for our Virtual Dressing Room – Kurti Try-On project.

It includes:
- Project overview and methodology.
- Technical concepts and techniques used.
- Project walkthrough video.
- Research publication reference.
- Project team and guide details.

**Note:** The source code, frontend implementation, model-training scripts, datasets and trained model checkpoints are not included in this repository.

## 📬 Contact

Thank you for taking the time to explore our project!

If you have any questions, suggestions, or would like to know more about the project, please feel free to reach out.

- **Ankita Kurade:**
- **Joylin Nadar:**

We would be happy to connect and discuss our work!
