# 🌿 Plant Identifier using Deep Learning

This project is part of the **Multimedia Signal Processing for Autonomous Systems** course.  
It is an autonomous system that identifies different types of plants based on their leaf images, using deep learning (TensorFlow + MobileNetV2).  
It can optionally detect the **health condition** of the leaf (healthy/diseased) and provides **care tips** for each plant.

---

## 🚀 Features
- 🌱 Plant identification using Convolutional Neural Networks (CNN)
- 🩺 Optional plant health classification (healthy vs diseased)
- 💡 Displays plant care tips
- 🌐 Simple Streamlit web interface
- 🔁 Transfer learning with MobileNetV2 for fast and accurate training
- 🧩 Organized modular structure with reusable scripts

---

## 🧠 Technologies Used
- **Python 3.10+**
- **TensorFlow / Keras**
- **OpenCV**
- **NumPy, Matplotlib**
- **Streamlit**

---

## ⚙️ Setup and Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/plant-identifier.git
   cd plant-identifier

    
2. **Install dependencies**

pip install -r requirements.txt

3. **Dataset**

data/
  train/
    basil/
    mango/
    neem/
  test/
    basil/
    mango/
    neem/

(Optional need to add data_health/ for health classification)

4. **Train the model**

python src/train.py

**This will save the model in models/plant_identifier.h5.**

5. **Run the demo**

    streamlit run streamlit_app/app.py

🌼 Example Output

When you upload a leaf image:

    The app predicts the plant name

    Shows the confidence score

    Provides a care tip

    (Optionally) Displays health condition

🧩 Project Structure

plant_identifier/
├── data/                # Training & test images
├── models/              # Saved models (.h5)
├── notebooks/           # Optional Jupyter notebooks
├── src/                 # Data loading & model training scripts
├── streamlit_app/       # Streamlit UI
├── requirements.txt     # Dependencies
├── .gitignore
└── README.md


🧠 Future Improvements

    Add more plant species

    Improve health diagnosis with larger datasets

    Deploy the model to mobile using TensorFlow Lite

👨‍💻 Author

Joy Chowdhury
Master’s in Internet and Multimedia Engineering
Università degli Studi di Genova