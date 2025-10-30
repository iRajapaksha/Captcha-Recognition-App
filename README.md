### Captcha Recognition CNN

A full-stack AI-powered web application that automatically recognizes and decodes captcha images using a Convolutional Neural Network (CNN).
The system includes a FastAPI backend serving the trained model and a Streamlit frontend for easy user interaction.

---

### Features

- Recognizes text in captcha images using a trained CNN model

- Built with TensorFlow / Keras for deep learning

- FastAPI backend for fast, async inference

- Streamlit frontend for uploading images and viewing results

- Seamless API–Frontend integration

- Modular, easy-to-extend code structure

---

### Project Architecture

```bash
captcha-recognition-cnn/
│
├── code.ipynb
├── streamlit_app.py         # Streamlit frontend
├── captcha_model.h5         # Trained CNN model
├── requirements.txt         # Project dependencies
└── README.md                # Documentation

```               
### Model Overview

The CNN model was trained on labeled captcha images to learn text recognition.
It processes grayscale captcha images, normalizes pixel values, and predicts the text character-by-character.

---

### Installation


Clone the Repository
```bash
git clone https://github.com/iRajapaksha/Captcha-Recognition-App.git
cd captcha-recognition-cnn
```

Create and Activate a Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate       # on Windows
# or
source venv/bin/activate    # on Linux/Mac
```

Install Dependencies
```bash
pip install -r requirements.txt
```

---

### Running the Application


Start the Streamlit Frontend
```bash
streamlit run streamlit_app.py
```

Frontend runs at 👉 http://localhost:8501
![Captcha Recognition Demo](screenshots/frontend.png)

---

### Using the Application

Open the Streamlit app in your browser.

Upload a captcha image (PNG/JPG).

Click "Recognize Captcha".

The model predicts and displays the recognized captcha text instantly.

---

### Author

- Ishara Rajapaksha
- Shashika Gurunayake
- Kavinda Aludeniya
- Sachintha Vidusanka