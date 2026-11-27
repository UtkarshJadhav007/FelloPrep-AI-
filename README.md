<div align="center">

# 🎓 FelloPrep
### AI-Powered Android Exam Preparation Marketplace

[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![TypeScript](https://img.shields.io/badge/Cloud_Functions-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://firebase.google.com/docs/functions)

<p align="center">
  <a href="#-about-the-project">About</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

</div>

---

## 📖 About the Project

**FelloPrep** is an Android-based exam preparation marketplace that connects students with curated study materials, mock tests, and AI-assisted learning tools. Built with a multi-role architecture, it supports **Students**, **Content Creators/Sellers**, and **Admins** in a single unified platform.

---

## ✨ Key Features

### 👨‍🎓 Student Panel
- **📚 Study Marketplace:** Browse, search, and access exam prep resources and courses.
- **🤖 AI-Powered Assistance:** Get smart study support and exam preparation guidance.
- **💾 Offline Access:** Local caching with SQLite for smooth performance.
- **📊 Progress Tracking:** Monitor completed materials and preparation milestones.

### ✍️ Content Creator / Seller Panel
- **📤 Upload & Manage Content:** Publish study notes, question banks, and test series.
- **📈 Creator Dashboard:** Track listings, engagement, and content updates.

### 🛡️ Admin Panel
- **✅ Content Moderation:** Review, approve, or reject creator submissions.
- **👥 User Management:** Oversee student and creator accounts across the platform.
- **☁️ Automated Backend:** Powered by Firebase Cloud Functions for secure server-side logic.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **📱 Mobile Frontend** | Android SDK, Java, XML |
| **🗄️ Local Database** | SQLite |
| **☁️ Cloud Database & Auth** | Firebase Firestore, Firebase Authentication |
| **⚡ Backend Logic** | Node.js, TypeScript (Firebase Cloud Functions) |
| **🔧 Build & IDE** | Android Studio, Gradle |

---

## 📸 Screenshots

| Login & Onboarding | Student Dashboard | Creator / Admin Panel |
| :---: | :---: | :---: |
| ![Login](screenshots/login.png) | ![Dashboard](screenshots/dashboard.png) | ![Admin](screenshots/admin.png) |

---

## 🚀 Getting Started

<details>
<summary><b>📋 Click to expand Setup & Installation Steps</b></summary>

### Prerequisites
- **Android Studio** (Latest stable version)
- **JDK 17+**
- **Firebase Account** (for Firestore & Cloud Functions)
- **Node.js** (if deploying Cloud Functions)

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/FelloPrep.git](https://github.com/your-username/FelloPrep.git)
cd FelloPrep
