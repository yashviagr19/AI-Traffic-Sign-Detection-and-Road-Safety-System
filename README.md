# TrafficSignDetection
An AI-powered web application that detects and classifies traffic signs using a Convolutional Neural Network (CNN). The model is trained on the German Traffic Sign Recognition Benchmark (GTSRB) dataset and deployed using Flask. Users can upload an image of a traffic sign, and the system will instantly predict its meaning.

📁 Dataset: GTSRB (German Traffic Sign Recognition Benchmark)

📌 Features

✔ Real-time traffic sign prediction from uploaded images
✔ Deep Learning model with 98%+ accuracy
✔ Supports 43 official traffic sign categories
✔ Simple and responsive web interface (HTML/CSS/JS)
✔ Deployed using Flask and GPU-free inference

🧠 Tech Stack
Component	Technology
Model Training	Python, TensorFlow/Keras, NumPy, OpenCV
Web Framework	Flask
Frontend	HTML, CSS, JavaScript
Deployment	Render / Local Server
Model Format	.h5 (Keras model)
🚀 Run Locally
🔧 Requirements

Install dependencies:

pip install -r requirements.txt

▶ Start the Flask app
python app.py


Then open in your browser:

http://localhost:5000

🖼 Screenshots (Optional)

Add screenshots of your UI here.

📂 Project Structure
├── app.py                  # Flask Application
├── model/
│   └── traffic_classifier_cnn.h5
├── templates/
│   ├── index.html
│   ├── upload.html
│   └── result.html
├── static/
│   ├── style.css
│   ├── script.js
│   └── sample-images/
├── requirements.txt
├── Procfile                # For deployment
├── runtime.txt             # Python runtime version
└── README.md

📊 Traffic Sign Classes

Supports all 43 classes from the GTSRB dataset, including:

Speed limit signs (20–120 km/h)

Stop, Yield, No Entry, No Passing

Road Work, Slippery Road, Pedestrian Crossing

Roundabout, Keep Right/Left, and more…

📈 Model Performance
Metric	Score
Training Accuracy	98%+
Validation Accuracy	High generalization
Final Test Accuracy	~98
