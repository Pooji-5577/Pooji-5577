## Hi there 👋

<!--
**Pooji-5577/Pooji-5577** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:<h1 align="center">Poojitha Gobburu</h1>

<p align="center">
<b>B.Sc. (Hons) Physics @ MIT World Peace University, Pune</b><br>
Deep learning · Uncertainty estimation · Scientific machine learning
</p>

<p align="center">
<a href="https://linkedin.com/in/poojitha-gobburu"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
<a href="mailto:poojitha.gobburu@mitwpu.edu.in"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

---

## About me

I work on how far deep learning models can be trusted beyond their test data.
I build and audit CNN pipelines, apply machine learning to space and atmospheric
data, and report limitations next to every result.

- **Research interests:** computer vision, generalisation under distribution shift, uncertainty estimation, scientific machine learning
- **Now:** research intern at the **National Atmospheric Research Laboratory (NARL)**, Department of Space, Government of India (Dec 2026 to Mar 2027)
- **Looking for:** a Summer 2027 research internship

---

## Current research

**Mie lidar denoising at NARL**
Working in the lidar group of Dr. K. Raghunath, Gadanki, on backscatter profiles of cirrus clouds and aerosols.
The aim is to compare Kalman and RLS adaptive filters with a 1D-CNN denoiser on photon-count Mie lidar data, with calibrated uncertainty.

---

## Highlights

| | |
|---|---|
| HackerRank Orchestrate (Dec 2026) | Ranked **#370 of 4,459** for building and deploying an AI agent |
| Paytm Build for India AI Hackathon 2026 | **Top 130 of 2,000+** applicants, selected for the Bangalore edition |
| ISRO Bharatiya Antariksh Hackathon 2026 | Solar flare nowcasting and forecasting on Aditya-L1 X-ray data |
| Razorpay AI Buildathon 2026 | Built FraudX for the AI Risk Manager track |
| Port Mortem Hackathon | Ported a 30+ algorithm Python library to a Rust core |

---

## Selected projects

### Visual speech recognition with a 3D-CNN
[Repository](https://github.com/Pooji-5577/REPO-NAME)
**Question:** can a 3D-CNN learn to classify visual speech from mouth movement across video frames?
- 3,000 clips, 15 speakers, 20 classes (10 words, 10 phrases), 15 frames per clip, 48 x 30 greyscale mouth crops
- Three Conv3D blocks (32/64/128 filters), 256-unit dense layer, dropout, trained with Adam
- **91.56% test accuracy** (88.22% validation), stratified 70/15/15 split
- **Limitation:** speakers overlap across splits, so unseen-speaker performance is not yet measured

`Python` `PyTorch` `NumPy` `OpenCV` `scikit-learn`

### FraudX: explainable payment fraud detection
[Repository](https://github.com/Pooji-5577/REPO-NAME)
**Question:** can every fraud-risk score come with evidence, so humans stay in control of payment actions?
- XGBoost on IEEE-CIS (590,540 transactions, 3.5% fraud) with a chronological 70/30 split
- **ROC-AUC 0.909 and PR-AUC 0.550**, ahead of random forest (0.467) and logistic regression (0.251)
- Threshold chosen on a validation window: 79.8% recall at 17.8% precision
- SHAP explanations inside a human-in-the-loop review interface

`Python` `XGBoost` `SHAP` `FastAPI` `Streamlit` `Supabase`

### Solar flare forecasting with Aditya-L1 SoLEXS
[Repository](https://github.com/Pooji-5577/REPO-NAME)
**Question:** do solar X-ray observations support flare nowcasting and 30-minute forecasting?
- Processed FITS data from the Solar Low Energy X-ray Spectrometer into temporal and spectral features
- Compared logistic regression, random forest, gradient boosting and ensembles
- **AUC 0.988 for nowcasting and 0.615 for time-separated forecasting**
- **Limitation:** detector labels are not independently verified flare ground truth

`Python` `Astropy` `FITS` `pandas` `scikit-learn`

### CIFAR-10: how much does a small CNN overfit?
[Repository](https://github.com/Pooji-5577/REPO-NAME)
**Question:** does dropout close the gap between training and held-out data?
- Without dropout: training accuracy 0.924 while validation loss rose from 0.855 to 1.485
- With dropout: validation loss 0.706 and **test accuracy 0.772**

`Python` `PyTorch`

### textdistance ported to Rust
[Repository](https://github.com/Pooji-5577/REPO-NAME)
Ported the 30+ algorithm `textdistance` Python library to a Rust core and verified it against the original tests (Port Mortem Hackathon).

`Rust` `Python`

---

## Experience

**App Developer, Globonexo International** (Apr 2026 to Nov 2026)
Built iOS and Android apps in Kotlin Multiplatform, including API integration, testing and debugging.

**App Developer and Web Developer, Couture Services Pvt. Ltd.** (Oct 2025 to Mar 2026)
Designed and built mobile and web products from Figma to delivery, including Ambel POS, Carry On and SmackCheck.

---

## Tech stack

**Machine learning**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)

CNNs, 3D CNNs, RNNs, LSTMs, Transformers, SHAP, RAG, LLM APIs

**Scientific computing**
Python, MATLAB, Astropy, FITS, time-series analysis

**Software and data**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

REST APIs, WebSockets, HTTP, TCP, SQL, ETL and ELT pipelines, Kotlin Multiplatform

**DevOps and cloud**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)

CI/CD pipelines, Kubernetes, Apache Kafka

---

## Education

**B.Sc. (Hons) Physics**, MIT World Peace University, Pune (2024 to 2028, expected)
Coursework: Artificial Intelligence and Machine Learning, Computational Physics, Quantum Physics, Mathematical Methods of Physics

---

## GitHub stats

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=Pooji-5577&show_icons=true&theme=dark&hide_border=true">
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Pooji-5577&layout=compact&theme=dark&hide_border=true">
</p>

---

<p align="center"><i>Open to Summer 2027 research internships. Feel free to reach out.</i></p>


