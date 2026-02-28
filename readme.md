# ChainShield AI

### Multi-Tier Supply Chain Fraud Detection & Management Platform

Developed by **Team TechGrootX**

---

## Overview

ChainShield AI is an intelligent fraud detection and management system designed to secure multi-tier supply chains. Modern supply chains involve multiple stakeholders such as manufacturers, distributors, wholesalers, and retailers, making them highly vulnerable to financial fraud.

Our platform uses a hybrid fraud detection approach combining rule-based validation and machine learning models to identify suspicious transactions, detect anomalies, and provide real-time fraud risk scoring.

---

## Problem Statement

**Multi-Tier Supply Chain Fraud Detection and Management**

Fraud in supply chains can occur at different levels in the form of:

* Fake invoices
* Duplicate payments
* Circular billing
* Inventory manipulation
* Shell companies
* Collusion between tiers

Traditional auditing systems are reactive and slow. ChainShield AI provides a proactive, AI-driven fraud prevention system.

---

## Key Features

✔ Real-time transaction monitoring \
✔ Dynamic fraud risk scoring\
✔ Rule-based anomaly detection\
✔ Machine learning-based fraud prediction\
✔ Supplier risk ranking\
✔ Multi-tier relationship graph visualization\
✔ Fraud alert generation system\
✔ Role-based dashboard access

---

## System Architecture

### Frontend

* React.js (Vite)
* Tailwind CSS
* Chart.js / Recharts

### Backend

* Node.js
* Express.js
* Sequelize ORM

### Database

* MySQL

### Machine Learning Engine

* Python
* Scikit-learn
* Isolation Forest
* Logistic Regression

---

## Fraud Detection Approach

### 1️⃣ Rule-Based Detection

* Duplicate invoice ID detection
* Abnormal pricing detection
* Repeated payments for same transaction
* Sudden transaction frequency spikes

### 2️⃣ Machine Learning-Based Detection

* Isolation Forest for anomaly detection
* Logistic Regression for fraud probability scoring
* Graph-based anomaly analysis for detecting circular billing networks

Each transaction is assigned a risk score. High-risk transactions trigger alerts for further investigation.

---

## Workflow

1. Transaction enters system
2. Backend validates data
3. Fraud engine calculates risk score
4. If risk threshold exceeded → Alert generated
5. Admin investigates via dashboard

---

## Project Structure

```
chainshield-ai/
│
├── client/          # React frontend
├── server/          # Node.js backend
├── ml-service/      # Python ML microservice
├── database/        # Schema & seed files
├── docs/            # Architecture diagrams & PPT
└── README.md
```

---

## Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/chainshield-ai.git
cd chainshield-ai
```

### 2️⃣ Setup Backend

```bash
cd server
npm install
npm start
```

### 3️⃣ Setup Frontend

```bash
cd client
npm install
npm run dev
```

### 4️⃣ Setup ML Service

```bash
cd ml-service
pip install -r requirements.txt
python app.py
```

---

## 🛡️ Future Enhancements

* Blockchain integration for secure transaction logging
* Graph Neural Networks (GNN)
* Predictive fraud trend analysis
* ERP system integration
* Real-time enterprise API integration

---

## Impact

ChainShield AI transforms traditional reactive auditing into proactive AI-powered fraud prevention. It increases transparency, reduces financial losses, and enhances trust across supply chain ecosystems.

---

# Team TechGrootX
### Team Members

Merosan P – Backend & System Architecture
merosan.se23@bitsathy.ac.in

Jayanthan S K - cloud and devops jayanthan212@gmail.com

Anuvarshini C T – Frontend Development & UI/UX
anuvarshini.ct23@bitsathy.ac.in

Govarthini G – Machine Learning & Data Analysis
govarthini.se23@bitsathy.ac.in

### Hackathon Details

Hackathon: IntelliTrace Hackathon 2026
Problem Statement: Multi-Tier Supply Chain Fraud Detection and Management
Project Title: ChainShield AI

---

## License

This project is developed for hackathon submission purposes.
