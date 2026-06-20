# 🐄 PashuNet AI
### AI-Powered Breed Recognition System for Indian Cattle & Buffaloes

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![PyTorch](https://img.shields.io/badge/PyTorch-DeepLearning-red)
![OpenCV](https://img.shields.io/badge/OpenCV-ComputerVision-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Under_Development-success)

---

# 📌 Problem Statement

### SIH Problem Statement ID: 25004

### Problem Title:
**Image-Based Breed Recognition for Cattle and Buffaloes of India**

### Theme:
**Agriculture, FoodTech & Rural Development**

### Category:
**Software**

### Team:
**Pashu-Setu**

---

# 📖 Project Overview

PashuNet AI is an intelligent computer vision platform designed to automatically identify the breed of Indian cattle and buffaloes from images.

India possesses more than 50 recognized indigenous cattle breeds and multiple buffalo breeds. Farmers, veterinarians, dairy cooperatives, and government agencies often face challenges in accurately identifying breeds due to similarities in physical appearance.

PashuNet AI leverages Deep Learning and Computer Vision techniques to provide instant breed identification using smartphone-captured images.

The platform aims to:

- Improve livestock record management
- Assist breed conservation programs
- Support dairy productivity enhancement
- Enable digital livestock registration
- Provide AI-powered breed verification

---

# 🎯 Objectives

### Primary Objectives

✅ Identify cattle breeds from images

✅ Identify buffalo breeds from images

✅ Provide confidence score for predictions

✅ Generate breed information reports

✅ Support mobile and web platforms

---

### Secondary Objectives

✅ Livestock digitalization

✅ Breed preservation initiatives

✅ Government livestock surveys

✅ Veterinary assistance

✅ Dairy cooperative integration

---

# 🚀 Key Features

## 🖼 Breed Detection

Upload an image and get:

- Breed Name
- Breed Category
- Confidence Score
- Breed Information
- Region of Origin

---

## 📊 Analytics Dashboard

- Total Predictions
- Breed Distribution
- Most Common Breeds
- Accuracy Metrics
- Farmer Statistics

---

## 📱 Mobile Friendly

- Responsive Design
- Works on Low-End Devices
- Fast Inference

---

## 🌐 Multi-Language Support

- English
- Hindi
- Marathi
- Gujarati
- Kannada
- Tamil

---

## 📍 Geo-tagging Support

Capture:

- GPS Location
- State
- District
- Breed Distribution Mapping

---

## 📄 Breed Information Module

Displays:

- Breed Name
- Scientific Classification
- Origin State
- Milk Yield
- Physical Characteristics
- Economic Importance

---

# 🐂 Supported Breeds

## Indigenous Cattle Breeds

| Breed |
|---------|
| Gir |
| Sahiwal |
| Red Sindhi |
| Tharparkar |
| Ongole |
| Rathi |
| Kankrej |
| Hallikar |
| Deoni |
| Amrit Mahal |
| Krishna Valley |
| Hariana |
| Nagori |
| Dangi |
| Khillari |

---

## Buffalo Breeds

| Breed |
|---------|
| Murrah |
| Jaffarabadi |
| Mehsana |
| Surti |
| Bhadawari |
| Nili Ravi |
| Pandharpuri |
| Toda |
| Nagpuri |

---

# 🏗 System Architecture

```text
                    ┌─────────────────┐
                    │  Mobile/Web App │
                    └────────┬────────┘
                             │
                             ▼
                 ┌─────────────────────┐
                 │ FastAPI Backend API │
                 └─────────┬───────────┘
                           │
          ┌────────────────┼───────────────┐
          │                │               │
          ▼                ▼               ▼

 ┌──────────────┐  ┌──────────────┐  ┌─────────────┐
 │ Image Upload │  │ Model Server │  │ PostgreSQL  │
 └──────────────┘  └──────────────┘  └─────────────┘
                           │
                           ▼

               ┌────────────────────────┐
               │ CNN / EfficientNet Model│
               └────────────────────────┘
                           │
                           ▼

                Breed Prediction Output
```

---

# 🧠 AI Model Pipeline

```text
Input Image
      │
      ▼
Image Preprocessing
      │
      ▼
Data Augmentation
      │
      ▼
Feature Extraction
      │
      ▼
CNN / EfficientNet
      │
      ▼
Softmax Classification
      │
      ▼
Breed Prediction
```

---

# 🛠 Tech Stack

## Frontend

- Next.js 15
- TypeScript
- Tailwind CSS
- ShadCN UI
- Recharts

---

## Backend

- FastAPI
- Python
- Pydantic
- JWT Authentication

---

## AI/ML

- PyTorch
- TensorFlow
- OpenCV
- Albumentations
- Scikit-Learn
- NumPy
- Pandas

---

## Database

- PostgreSQL

---

## Cloud

- AWS S3
- AWS EC2
- Docker
- Nginx

---

# 📂 Project Structure

```text
PashuNetAI/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── public/
│   └── types/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── services/
│   │   ├── models/
│   │   ├── database/
│   │   ├── middleware/
│   │   └── utils/
│   │
│   └── requirements.txt
│
├── ai-model/
│   ├── datasets/
│   ├── training/
│   ├── notebooks/
│   ├── weights/
│   └── inference/
│
├── docs/
│
├── docker/
│
├── tests/
│
├── .env.example
│
├── docker-compose.yml
│
└── README.md
```

---

# 🔐 Authentication Features

- JWT Authentication
- Role Based Access Control
- Secure Password Hashing
- Protected Routes
- Refresh Tokens

---

# 📊 Database Schema

## Users

```sql
id
name
email
password
role
created_at
```

---

## Predictions

```sql
id
user_id
image_url
predicted_breed
confidence
created_at
```

---

## Breed Information

```sql
id
breed_name
animal_type
origin_state
milk_yield
description
```

---

# 📈 Model Training

## Dataset Collection

Sources:

- Government Breed Registries
- ICAR-NBAGR
- Dairy Boards
- Open Agricultural Datasets

---

## Image Augmentation

- Rotation
- Cropping
- Flipping
- Brightness Adjustment
- Contrast Enhancement

---

## Model Candidates

- ResNet50
- EfficientNet B3
- EfficientNet B4
- Vision Transformer (ViT)

---

# 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/PashuNetAI.git

cd PashuNetAI
```

---

## Backend Setup

```bash
cd backend

python -m venv venv

source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run server

```bash
uvicorn app.main:app --reload
```

---

## Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

---

# 🐳 Docker Setup

```bash
docker-compose up --build
```

---

# 📡 API Endpoints

## Upload Image

```http
POST /api/v1/predict
```

Request:

```json
{
  "image": "cattle.jpg"
}
```

Response:

```json
{
  "breed": "Gir",
  "confidence": 97.5,
  "animal_type": "Cattle",
  "origin": "Gujarat"
}
```

---

## Get Breed Details

```http
GET /api/v1/breeds/{breed}
```

---

## Get Analytics

```http
GET /api/v1/analytics
```

---

# 🧪 Future Enhancements

- Video Based Detection
- Disease Detection
- Weight Estimation
- Age Prediction
- Milk Yield Prediction
- Offline Mobile App
- Farmer Chatbot
- Veterinary Recommendation System

---

# 🌱 Social Impact

### Farmers

- Easy breed identification
- Better livestock management

### Government

- Breed census automation
- Breed conservation support

### Dairy Industry

- Improved productivity tracking

### Researchers

- Breed analytics and monitoring

---

# 🏆 Expected Outcomes

- 90%+ Breed Classification Accuracy
- Real-Time Prediction (<3 seconds)
- Mobile-Friendly Deployment
- National Livestock Digitalization Support

---

# 👨‍💻 Team Pashu-Setu

### Smart India Hackathon 2025

Problem Statement ID: 25004

Image-Based Breed Recognition for Cattle and Buffaloes of India

Theme: Agriculture, FoodTech & Rural Development

---

# 📜 License

This project is licensed under the MIT License.

---

# ⭐ Support

If you found this project useful:

⭐ Star the Repository

🍴 Fork the Project

🐛 Raise Issues

🚀 Contribute to Development

---

## "Empowering Indian Farmers through Artificial Intelligence and Computer Vision."
