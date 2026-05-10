[README.md](https://github.com/user-attachments/files/27563618/README.md)
#  CommunityAI — AI-Powered Community Problem Detection & Analysis System

> Final Year Project | University of Management and Technology (UMT), Lahore  
> Supervisor: Dr. Usman Inayat | School of Science & Technology

---

##  Overview

**CommunityAI** is a smart, AI-powered complaint management platform designed for residential societies. It replaces slow, manual complaint processes with a digital system that lets residents submit issues via a mobile app, while AI automatically classifies, prioritizes, and routes them to the right department.

The system combines a **Flutter Android app**, a **Django REST backend**, a **React.js admin dashboard**, and an **AI pipeline** built with NLP and computer vision.

---

##  Problem Statement

Residential societies in urban Pakistan still rely on manual, paper-based processes for reporting community issues like water shortages, garbage accumulation, electricity failures, and security threats. This leads to:

- Delays in complaint resolution
- Lack of transparency for residents
- No intelligent prioritization for administrators

**CommunityAI solves this** by digitizing the entire lifecycle — from complaint submission to resolution — with AI-driven automation at every step.

---

## 🎯 Key Features

| Feature | Description |
|---|---|
|  Mobile App (Android) | Residents submit complaints with text, image, and GPS location |
|  AI Classification | Auto-categorizes complaints using TF-IDF + Logistic Regression |
|  Severity Detection | Assigns urgency level (Low / Medium / High / Critical) |
|  Image Analysis | Detects issues from photos using MobileNetV2 (CNN) |
|  Trend Analysis | K-Means clustering to identify recurring problem hotspots |
|  Real-Time Notifications | Firebase Cloud Messaging for instant updates |
|  Admin Dashboard | React.js web dashboard with analytics, filters, and task assignment |

---

##  AI Pipeline

```
Complaint Submitted
       │
       ├──► Text Analysis (TF-IDF + Logistic Regression)
       │         └──► Category: Sanitation / Utilities / Roads / Security / Maintenance
       │
       ├──► Image Analysis (MobileNetV2 CNN)
       │         └──► Detects: Garbage / Water Leakage / Damaged Infrastructure
       │
       └──► Severity Score (Low / Medium / High / Critical)
                 └──► Routed to correct department via Admin Dashboard
```

---

## 🛠️ Tech Stack

### Mobile App
- Flutter (Android)
- Firebase Authentication
- Firebase Cloud Messaging (Push Notifications)

### Backend
- Python / Django REST Framework
- PostgreSQL (structured complaint data)
- AWS S3 (complaint image storage)
- Deployed on Railway.app

### AI / NLP
- TF-IDF Vectorization
- Logistic Regression (complaint classification)
- MobileNetV2 CNN (image-based problem detection)
- K-Means Clustering (trend & hotspot analysis)
- Trained on Google Colab using 311 complaint datasets

### Admin Dashboard
- React.js
- Real-time complaint monitoring
- Analytics, filters, and role-based access control

---

##  System Architecture

```
┌─────────────────┐         ┌──────────────────────┐
│  Resident App   │──────►  │  Django REST Backend  │
│  (Flutter/Android)│       │  + AI Pipeline        │
└─────────────────┘         └──────────┬───────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
             PostgreSQL             AWS S3           Firebase FCM
           (complaint data)    (image storage)    (notifications)
                                        │
                                        ▼
                              ┌─────────────────┐
                              │  Admin Dashboard │
                              │   (React.js)     │
                              └─────────────────┘
```

---

## 👥 Team

| Name | Role |
|---|---|
| **Armeen Fatima** | Complaint Submission UI, Forgot Password Flow, Sprint Planning, GPS Screen |
| Fatima Zaman | Login & Registration UI, Admin Dashboard, Sprint Lead |
| Kinza | Complaint Detail & Status Screens, Confirmation Flow |
| Asma | Admin Complaint Detail, Screen Review & Handoff |

**Supervisor:** Dr. Usman Inayat, UMT Lahore

---

## 📋 Project Status

| Sprint | Focus | Status |
|---|---|---|
| Sprint 1 | UI/UX Design — Authentication, Complaint Submission, Admin Dashboard | ✅ Completed |
| Sprint 2 | Backend Development — Django setup, Database schema, Auth API | 🔄 In Progress |
| Sprint 3 | AI Integration — NLP classifier, Image analysis pipeline | 📅 Upcoming |
| Sprint 4 | Testing & Deployment | 📅 Upcoming |

**Sprint 1 Metrics:** 27/27 story points completed · 0 carryover items · 12 Figma screens approved by supervisor

---

## 🗂️ Repository Structure

```
AI-Community-Problem-Detection/
├── docs/               # FYP documentation (Chapters 1–4)
├── design/             # Figma screen exports
├── backend/            # Django REST API
├── mobile/             # Flutter Android app
├── dashboard/          # React.js admin panel
├── ai_models/          # NLP + CV model scripts
└── README.md
```

---

## 📄 Documentation

Full project documentation including:
- Problem Statement & Objectives
- Domain Analysis & Stakeholder Analysis
- Product Backlog (Epics & User Stories)
- Sprint Plans, Reviews & Retrospectives
- Test Cases (TID-1 through TID-5)

Available in the `/docs` folder.

---

## 🎓 Academic Context

- **University:** University of Management and Technology (UMT), Lahore
- **Program:** BS Software Engineering — 7th Semester
- **Course:** Final Year Project (FYP-1)
- **Year:** 2025–2026

---

*Built with ❤️ by Team CommunityAI | UMT Lahore*
