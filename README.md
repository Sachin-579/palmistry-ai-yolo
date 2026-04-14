# 🖐️🔮 AI-Powered Palmistry & Zodiac Prediction System using YOLO

This project is an AI-based Palmistry System that detects palm symbols using a custom-trained YOLOv8 model and provides interpretations. Additionally, it integrates zodiac sign prediction and life path number analysis to deliver personality insights, combining palm analysis with astrology-based interpretations for a comprehensive prediction system.

🚀 Features

- 🔍 Detects palm symbols from uploaded images
- 🧠 Uses custom-trained YOLOv8 model (`best.pt`)
- 📊 Displays symbol count, level, and meaning
- 🔮 Predicts **Zodiac Sign** based on date of birth
- 🔢 Calculates **Life Path Number** (Numerology)
- 📈 Generates combined **Palm + Astrology-based interpretation**
- 💻 Interactive UI built with Streamlit

---

## 🧰 Tech Stack

- Python
- YOLOv8 (Ultralytics)
- OpenCV
- Streamlit
- NumPy / Pandas

---

## 📥 Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Sachin-579/palmistry-ai-yolo.git
cd palmistry-ai-yolo
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
⚠️ Download Trained Model (IMPORTANT)

Due to large file size, the trained model is hosted externally.

👉 Download here:
https://drive.google.com/file/d/1kziedNjbCvaWNrZpNM7EpEWc67EsnxtP/view?usp=sharing
📌 After downloading:
Rename file (if needed) to:
best.pt
Place it inside project folder:
palmistry-ai-yolo/
│
├── best.pt   ✅
├── zodiac.py
├── requirements.txt
▶️ Run the Application
streamlit run zodiac.py
📊 Output
The system provides:
✋ Palm symbol detection and visualization
📊 Symbol count and interpretation
🔮 Zodiac sign prediction
🔢 Life path number calculation
🧠 Combined personality and future insights
⚠️ Note
If best.pt is not provided, the system will fallback to YOLO default model (yolov8n.pt), which gives incorrect/general results.
Always use the trained model for accurate palm symbol detection.
📌 Future Improvements
Improve model accuracy
Add real-time webcam detection
Deploy on cloud (Streamlit Cloud / HuggingFace)
Enhance UI/UX
👨‍💻 Author

Sachin S
GitHub: https://github.com/Sachin-579
