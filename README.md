<div align="center">

# 🎓 FelloPrep
### **AI-Powered Android Exam Preparation Marketplace**

<p align="center">
  A unified Android platform connecting students with curated study materials, independent content creators, and AI-driven exam preparation tools.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/UI-XML%20%7C%20Material-4285F4?style=for-the-badge&logo=android&logoColor=white" alt="XML"/>
  <img src="https://img.shields.io/badge/Local%20DB-SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Backend-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/Database-Cloud%20Firestore-FF6F00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firestore"/>
  <img src="https://img.shields.io/badge/Cloud%20Functions-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
</p>

<p align="center">
  <a href="#-about-the-project">About</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-ai-powered-learning-engine">AI Engine</a> •
  <a href="#%EF%B8%8F-application-architecture">Architecture</a> •
  <a href="#%EF%B8%8F-installation--setup">Setup</a> •
  <a href="#-ui--design-guidelines">Design</a>
</p>

</div>

---

## 📌 Table of Contents

- [📖 About the Project](#-about-the-project)
- [🎯 Problem Statement](#-problem-statement)
- [🎯 Project Objectives](#-project-objectives)
- [✨ Key Features](#-key-features)
  - [👨‍🎓 Student Panel](#-student-panel)
  - [✍️ Content Creator / Seller Panel](#️-content-creator--seller-panel)
  - [🛡️ Admin Panel](#️-admin-panel)
- [🤖 AI-Powered Learning Engine](#-ai-powered-learning-engine)
- [🛠️ Technology Stack](#️-technology-stack)
- [🏗️ Application Architecture](#️-application-architecture)
- [🔑 Authentication & Role-Based Access](#-authentication--role-based-access)
- [🔥 Firebase & Hybrid Database Integration](#-firebase--hybrid-database-integration)
- [⚙️ Installation & Setup](#️-installation--setup)
- [▶️ Build & Run](#️-build--run)
- [📂 Project Structure](#-project-structure)
- [🎨 UI & Design Guidelines](#-ui--design-guidelines)
- [🛡️ Security & Data Protection](#️-security--data-protection)
- [🧪 Testing](#-testing)
- [🚧 Development Status](#-development-status)
- [🚀 Future Enhancements](#-future-enhancements)
- [👨‍💻 Developer](#-developer)
- [📄 License](#-license)

---

## 📖 About the Project

**FelloPrep** is an AI-powered Android exam preparation marketplace built to modernize how students discover study resources and prepare for competitive and academic exams.

Unlike static note-sharing apps, FelloPrep operates as a **three-sided digital ecosystem**:

- 👨‍🎓 **Student Panel** – Browse the marketplace, access curated notes and mock tests, practice with AI-generated quizzes, and track weak areas.
- ✍️ **Content Creator / Seller Panel** – Publish structured study materials, question banks, and test series while tracking engagement and listings.
- 🛡️ **Admin Panel** – Moderate creator submissions, manage user accounts, and maintain platform quality and security.

The application uses a **hybrid data architecture** combining **Cloud Firestore** for real-time cloud synchronization, **SQLite** for fast offline access, and **Firebase Cloud Functions (Node.js / TypeScript)** for secure server-side automation.

### 🌟 Project Vision

To build an intelligent, student-friendly marketplace where high-quality exam resources meet personalized AI preparation—making focused, effective studying accessible anywhere.

---

## 🎯 Problem Statement

Students preparing for exams often struggle with scattered study materials, unverified notes, and generic practice tests that fail to target their specific weak topics. Meanwhile, educators and independent toppers who create high-value notes lack a dedicated mobile platform to organize, publish, and distribute their content cleanly.

**FelloPrep** bridges this gap by combining a moderated study-material marketplace with AI-assisted weak-spot analysis and automated quiz generation inside a single Android application.

---

## 🎯 Project Objectives

- 🛒 Create a centralized mobile marketplace for verified exam preparation resources.
- 🤖 Integrate AI-powered quiz generation and weak-spot analysis for personalized learning.
- ✍️ Empower educators and content creators to publish and manage study materials seamlessly.
- 🛡️ Enforce strict content moderation and role-based access through an Admin Panel.
- 💾 Support offline-friendly studying using local SQLite caching.
- ⚡ Automate backend workflows securely using Firebase Cloud Functions.
- 🎨 Deliver a clean, distraction-free, minimalist student UI.

---

## ✨ Key Features

### 👨‍🎓 Student Panel

Designed for focused, distraction-free exam preparation and resource discovery.

#### 🏠 Student Dashboard
- Personalized overview of active study materials, recent quizzes, and progress.
- Quick navigation to marketplace listings, saved notes, and AI practice tools.

#### 🛒 Study Marketplace
- Browse and search curated study notes, question banks, and mock test series.
- Filter resources by subject, exam category, or creator.
- View detailed previews and resource metadata before accessing.

#### 📚 Digital Library & Offline Access
- Access enrolled and saved study materials in one place.
- Local **SQLite** caching for smooth performance and offline availability.

#### 📊 Performance & Progress Tracking
- Track completed quizzes, accuracy trends, and subject-wise readiness.
- Identify recurring mistakes to guide revision sessions.

---

### ✍️ Content Creator / Seller Panel

Built for educators, mentors, and top-performing students to publish and manage content.

#### 📤 Content Publishing
- Upload structured study notes, PDFs, question banks, and practice test series.
- Categorize materials with clear titles, descriptions, and exam tags.

#### 📈 Creator Dashboard
- Monitor published listings, approval status, and student engagement.
- Edit, update, or retire existing study resources.

---

### 🛡️ Admin Panel

Provides full oversight to maintain content quality and platform integrity.

#### ✅ Content Moderation
- Review pending study materials submitted by creators.
- Approve high-quality content for the marketplace or reject submissions with feedback.

#### 👥 User & Role Management
- Oversee Student and Content Creator accounts.
- Manage account status, permissions, and role assignments.

#### ☁️ Automated Backend Operations
- Server-side validation, role enforcement, and background tasks powered by **Firebase Cloud Functions**.

---

## 🤖 AI-Powered Learning Engine

FelloPrep integrates intelligent study tools designed to help students learn smarter rather than harder:

| Feature | How It Helps Students |
| :--- | :--- |
| **🎯 AI Weak-Spot Analysis** | Analyzes quiz performance and error patterns to highlight topics that need immediate revision. |
| **🧠 AI Quiz Generation** | Dynamically generates targeted practice quizzes to reinforce weak subjects and test exam readiness. |
| **💡 Smart Study Guidance** | Recommends focused practice flows based on recent accuracy and preparation milestones. |

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **📱 Mobile Frontend** | Java, XML, Android SDK | Native Android application development |
| **🎨 UI Framework** | Material Design | Clean, responsive, minimalist UI components |
| **🗄️ Local Storage** | SQLite | Offline caching and fast local data persistence |
| **🔐 Authentication** | Firebase Authentication | Secure email/password login and session handling |
| **☁️ Cloud Database** | Cloud Firestore | Real-time NoSQL storage for users, content, and quizzes |
| **⚡ Serverless Backend** | Node.js, TypeScript | Firebase Cloud Functions for secure server-side logic |
| **⚙️ Build System** | Gradle (`9.8.0`) | Dependency management and APK builds |

### 💻 Development Environment

| Configuration | Details |
| :--- | :--- |
| **Platform** | Android |
| **Language** | Java (App) & TypeScript (Cloud Functions) |
| **Package Name** | `com.example.felloprep` |
| **IDE** | Android Studio |
| **Backend** | Firebase (Auth, Firestore, Cloud Functions) |
| **Local Database** | SQLite |

---

## 🏗️ Application Architecture

FelloPrep follows a modular, layered architecture separating UI screens, local/cloud data layers, and serverless backend logic.

### 📦 Core Components

| Component | Responsibility |
| :--- | :--- |
| **Activities & Fragments** | Screen-level navigation and modular UI views |
| **Adapters** | Rendering marketplace lists, quizzes, and dashboards |
| **Models** | Structured data entities for Users, Courses, Notes, and Quizzes |
| **SQLite Helper** | Local caching and offline data persistence |
| **Firebase Services** | Cloud Firestore queries and Authentication |
| **Cloud Functions** | Server-side triggers, moderation workflows, and secure logic |

### 🔄 Role-Based Application Workflow

```text
                        🎓 FELLOPREP APP
                               │
                         LOGIN / AUTH
                               │
                    FIREBASE AUTHENTICATION
                               │
                     FIRESTORE ROLE CHECK
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
    👨‍🎓 STUDENT           ✍️ CREATOR            🛡️ ADMIN
       PANEL                PANEL                PANEL
          │                    │                    │
  • Browse Marketplace  • Upload Notes/Tests  • Approve/Reject Content
  • AI Quiz & Analysis  • Manage Listings     • Manage Users & Roles
  • Offline SQLite Sync • Track Engagement    • Platform Moderation
          │                    │                    │
          └────────────────────┼────────────────────┘
                               ▼
              ☁️ CLOUD FIRESTORE + ⚡ CLOUD FUNCTIONS
                               │
                         🗄️ SQLITE CACHE

Role,Access Scope
• 👨‍🎓 STUDENT,"Marketplace browsing, study library, AI quiz generation, weak-spot analysis, and progress tracking."
• ✍️ CREATOR,"Content upload portal, listing management, and creator performance dashboard."
• 🛡️ ADMIN,"Full moderation queue, user/creator account management, and platform oversight."
git clone [https://github.com/your-username/FelloPrep.git](https://github.com/your-username/FelloPrep.git)
cd FelloPrep

🔥 Firebase & Hybrid Database Integration
• 🔐 Firebase Authentication: Manages user sign-up, login, and secure session tokens.
• ☁️ Cloud Firestore: Stores user profiles, role mappings, marketplace listings, moderation queues, and quiz records.
• ⚡ Firebase Cloud Functions (Node.js / TypeScript): Executes trusted backend logic, automated status updates, and server-side validations.
• 🗄️ SQLite: Caches frequently accessed data locally on the device for faster load times and offline resilience.


⚙️ Installation & Setup
Prerequisites
• Android Studio (Latest stable version)
• JDK 17+ (compatible with Gradle 9.8.0)
• Node.js & npm (for Firebase Cloud Functions)

1️⃣ Clone the Repository
- git clone [https://github.com/your-username/FelloPrep.git](https://github.com/your-username/FelloPrep.git)
cd FelloPrep

2️⃣ Configure Firebase
1. Open the Firebase Console and create a new project (FelloPrep).
2. Register an Android app using package name:
   com.example.felloprep
3. Download google-services.json and place it inside the app/ directory:
   app/google-services.json
4. Enable Firebase Authentication (Email/Password) and Cloud Firestore.

3️⃣ Deploy Cloud Functions (Optional / Backend)
cd functions
npm install
npm run build
firebase deploy --only functions

4️⃣ Sync & Open in Android Studio
1. Launch Android Studio and open the FelloPrep folder.
2. Wait for Gradle to sync all dependencies.
3. Connect an Android device or start an Emulator.

▶️ Build & Run
Run these commands from the project root directory on Windows:
# Verify Gradle environment
.\gradlew.bat -version

# Run unit tests
.\gradlew.bat testDebugUnitTest

# Build Debug APK
.\gradlew.bat assembleDebug

APK Output Location:
app/build/outputs/apk/debug/app-debug.apk


📂 Project Structure
FelloPrep/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/felloprep/
│   │   │   │   ├── activities/        # Core screens & navigation
│   │   │   │   ├── adapters/          # RecyclerView adapters
│   │   │   │   ├── database/          # SQLite local database helpers
│   │   │   │   ├── models/            # Data models (User, Material, Quiz)
│   │   │   │   ├── panels/
│   │   │   │   │   ├── admin/         # Admin moderation & user management
│   │   │   │   │   ├── creator/       # Creator upload & dashboard modules
│   │   │   │   │   └── student/       # Marketplace, library & AI quiz modules
│   │   │   │   └── utils/             # Helpers & constants
│   │   │   ├── res/                   # XML layouts, drawables, colors, themes
│   │   │   └── AndroidManifest.xml
│   │   └── test/                      # Unit tests
│   ├── google-services.json           # Firebase config (excluded via .gitignore)
│   └── build.gradle
├── functions/                         # Node.js / TypeScript Cloud Functions
├── screenshots/                       # App UI screenshots
├── firestore.rules                    # Firestore security rules
├── .gitignore
└── README.md


🎨 UI & Design Guidelines
FelloPrep is built around a minimalist,
student-friendly visual identity designed to reduce eye strain during long study sessions.

🎨 Brand & Color Palette
Element,Style / Accent,Usage
Primary Surface,Minimalist Light Theme,"Clean, distraction-free reading and study screens"
Primary Accent,Indigo Accent,"Buttons, active navigation states, and highlights"
Brand Identity,Burgundy Velvet FP Monogram,"App icon, splash screen, and brand headers"

✨ Design Principles
• Clean visual hierarchy with generous spacing.
• Consistent navigation across Student, Creator, and Admin panels.
• Responsive XML layouts supporting multiple Android screen sizes.


🛡️ Security & Data Protection
• 🔐 Firebase Authentication secures all user sessions and credentials.
• 🛡️ Firestore Security Rules enforce strict role-based read/write permissions.
• ⚡ Cloud Functions keep sensitive validation logic off the client device.
• 🚫 Secrets Protection: google-services.json, API keys, and service account credentials are excluded from version control via .gitignore.


🧪 Testing
• Functional Testing: Verified login flows, role-based panel routing, marketplace browsing, creator uploads, admin moderation, and AI quiz workflows.
• Offline Testing: Verified SQLite caching and local data retrieval.
• Build Verification: Tested Gradle syncs and debug APK generation via Android Studio and gradlew.bat.


Module,Status,Scope
• 🔐 Authentication & Roles,✅ Active,Email/password login + 3-role routing
• 👨‍🎓 Student Marketplace,✅ Active,"Resource discovery, library & progress"
• ✍️ Creator Panel,✅ Active,Content publishing & listing management
• 🛡️ Admin Panel,✅ Active,Content moderation & user oversight
• 🤖 AI Learning Engine,✅ Active,Weak-spot analysis & quiz generation
• 🗄️ SQLite & Cloud Sync,✅ Active,Hybrid offline + Firestore architecture


🚀 Future Enhancements
• 💳 Integrated payment gateway for paid creator courses and test series.
• 🔔 Push notifications via Firebase Cloud Messaging (FCM) for new quizzes and approvals.
• 📈 Advanced AI study roadmaps and daily revision streaks.
• 🌙 Full Dark Mode theme toggle.
• 🏆 Peer leaderboards and timed live mock exams.


👨‍💻 Developer
Utkarsh Jadhav
Android Application Developer | B.Sc. Computer Science
