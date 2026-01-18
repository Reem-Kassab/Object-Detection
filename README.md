# 💸 Money Detection System using YOLOv8

## 📝 Description
This project demonstrates a computer vision application for **Object Detection** specifically designed to identify currency notes. Leveraging the power of the **YOLOv8** (You Only Look Once) architecture, the model was trained on a custom dataset sourced from **Roboflow**.

The system is capable of performing inference in **real-time** using a webcam, making it practical for live detection scenarios. It also supports video file inference as a fallback or for testing purposes.

## 🚀 Key Features
* **Custom Training:** Fine-tuned YOLOv8 model on a labeled Money dataset.
* **Real-Time Detection:** Seamless integration with OpenCV to utilize the webcam for live object tracking.
* **Video Inference:** Ability to process pre-recorded videos if a camera is unavailable.
* **High Accuracy:** Utilizes the state-of-the-art YOLOv8 algorithm for fast and accurate bounding box prediction.

## 🛠️ Technologies Used
* **Model:** YOLOv8 (Ultralytics)
* **Language:** Python
* **Libraries:** OpenCV, Ultralytics, NumPy
* **Dataset Source:** Roboflow

## 📸 Demo
*(You can add a screenshot or a GIF of your system detecting money here)*

## 💻 How to Run
1.  Clone the repository.
2.  Install requirements: `pip install ultralytics opencv-python`
3.  Run the script:
    ```bash
    python test.py
    ```
*(Note: Ensure your webcam is connected or provide the path to a test video).*
