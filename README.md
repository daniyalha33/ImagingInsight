# ImagingInsight

**An AI-assisted learning platform for abdominal CT interpretation.**
Final Year Project, BS Computer Science (2022–2026), COMSATS University Islamabad.

- **Authors:** Muhammad Daniyal Haider (FA22-BCS-056), Muneeb Aslam (FA22-BCS-077)
- **Supervisor:** Dr. Tahir Mustafa Madni
- **Co-supervisor:** Dr. Uzair Iqbal Janjua

## Overview

Radiology training relies heavily on manual image reading with limited visual support and little automated feedback. ImagingInsight lets students upload abdominal CT volumes (NIfTI), view AI-generated multi-organ segmentations, study them in synchronized axial / coronal / sagittal views, and take auto-graded assessments. Teachers publish content and quizzes, and administrators manage roles and monitor the system.

## Key features

- **3D organ segmentation:** U-Net-style encoder–decoder model (PyTorch) producing organ masks and colour-coded overlays.
- **AI report generation:** per-organ voxel count, estimated volume and simple size-abnormality flags, exported as structured reports.
- **Learning portal:** classes, join codes, notes and media tagged by organ/topic, teacher–student Q&A.
- **Assessments:** MCQ quizzes and segmentation-based quizzes graded automatically (Dice / IoU).
- **Analytics:** student progress, leaderboards, cohort dashboards for teachers and admins.
- **Security:** JWT authentication and role-based access control (student / teacher / principal-admin).

## System architecture

Microservices behind a REST API gateway (HTTPS/JSON):

| Layer | Technology |
|---|---|
| Web portal (teachers, admins) | React, Tailwind CSS |
| Student mobile app | Flutter / Dart |
| Backend APIs and services | Node.js, Express, JWT |
| AI segmentation service | Python, FastAPI, PyTorch |
| Database / storage | MongoDB; NIfTI volumes and masks in file storage |

**GPU inference:** segmentation was trained and served on a Kaggle GPU notebook, exposed to the backend through an ngrok tunnel.

## Repositories

| Component | Repository |
|---|---|
| Main repo and documentation (this one) | [ImagingInsight](https://github.com/daniyalha33/ImagingInsight) |
| Web frontend | [ImagingInsight_web](https://github.com/daniyalha33/ImagingInsight_web) |
| Backend services | [node-app-services-fyp](https://github.com/daniyalha33/node-app-services-fyp) |
| Segmentation quiz microservice | [Segmentation-Quiz-Microservice](https://github.com/daniyalha33/Segmentation-Quiz-Microservice) |
| Medical RAG module | [Medical-Rag-For-ImagingInsight](https://github.com/daniyalha33/Medical-Rag-For-ImagingInsight) |
| 3D segmentation model (Kaggle notebook) | [Kaggle notebook](https://www.kaggle.com/code/daniyalhaiderppihj/notebook778c3b8f08) |

## Segmentation model

- **Dataset:** BTCV multi-organ abdominal CT (13 organ classes plus background), 80/20 train/validation split.
- **Pre-processing:** HU clipping and intensity normalisation, resampling to a common spacing, 3D patch extraction, random rotation/flip augmentation.
- **Training:** weighted loss to handle class imbalance; trained on a Kaggle GPU (Tesla P100 / T4, 16 GB).
- **Metrics:** Dice similarity coefficient (overall and per organ) and IoU.
- **Results:** `<add your final mean Dice / per-organ Dice here>`

## My contribution

- **Muhammad Daniyal Haider:** implementation of the whole system, including the AI segmentation pipeline, backend services, web frontend, segmentation quiz microservice and medical RAG module.
- **Muneeb Aslam:** project documentation (requirements, design and testing report).

## Running the project

Each repository contains its own setup notes. In general:

1. Start MongoDB and the Node.js backend (`node-app-services-fyp`).
2. Run the Kaggle segmentation notebook and set the ngrok URL in the backend configuration.
3. Start the web frontend (`ImagingInsight_web`).

Configuration values (API keys, ngrok tokens, database URLs) are supplied through environment variables and are not committed to the repositories.

## Data and privacy

Only publicly available, de-identified datasets are used. No patient data is stored in these repositories.

## Documentation

The full project report (requirements, design, testing) is available on request.
