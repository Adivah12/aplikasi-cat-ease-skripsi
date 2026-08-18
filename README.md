Tentu. Saya rapikan sekaligus membuatnya lebih **profesional, konsisten, dan enak dibaca di GitHub**. Saya juga memperbaiki struktur heading, code block, badge, deskripsi proyek, serta bagian instalasi dan CI/CD.

# 🐱 CatEase Mobile App

[![Capacitor](https://img.shields.io/badge/Capacitor-v6-blue.svg)](https://capacitorjs.com/)
[![Platform](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com/)
[![CI/CD](https://img.shields.io/badge/GitHub%20Actions-Automated%20Build-blueviolet.svg)](#-cicd-workflow)
[![License](https://img.shields.io/badge/License-Academic-lightgrey.svg)](#)

**CatEase** is a hybrid Android mobile application developed to classify **cat skin diseases** using an AI-powered image classification model.

The application allows users to capture or upload images of a cat's skin and send them to a cloud-hosted **Flask REST API** for real-time disease classification.

### 🩺 Supported Classifications

The application currently supports four classification categories:

* 🐱 **Healthy**
* 🦠 **Scabies**
* 🍄 **Ringworm**
* 🪰 **Flea Allergy**

> 🎓 **Undergraduate Thesis Implementation**
> This project is developed as part of the undergraduate thesis titled **"Analisis Perbandingan Kinerja Model Pre-Trained CNN Pada Aplikasi Mobile Untuk Klasifikasi Penyakit Kulit Pada Kucing"** at **Universitas Krisnadwipayana**.

---

## ✨ Features

* 📷 **Camera Capture**
  Capture images of affected cat skin directly using the device camera.

* 🖼️ **Image Upload**
  Select existing images from the device gallery for classification.

* 🤖 **AI-Based Classification**
  Send images to a cloud-hosted Flask API for machine learning inference.

* ⚡ **Real-Time Prediction**
  Receive classification results from the AI model with low latency.

* 📱 **Native Android Integration**
  Built as a hybrid application using Capacitor and the Android SDK.

* 🔄 **Automated APK Build**
  GitHub Actions automatically builds the Android application when changes are pushed to the repository.

---

## 🛠️ Tech Stack

| Technology         | Description                                                 |
| ------------------ | ----------------------------------------------------------- |
| **Capacitor v6**   | Cross-platform native bridge                                |
| **HTML5**          | Application structure                                       |
| **CSS3**           | Application styling                                         |
| **JavaScript**     | Frontend logic and API integration                          |
| **Android SDK**    | Native Android platform                                     |
| **Gradle**         | Android build system                                        |
| **Flask**          | Backend REST API                                            |
| **GitHub Actions** | CI/CD and automated APK build                               |
| **REST API**       | Communication between mobile client and AI inference server |

---

## 📂 Project Structure

```text
aplikasi-cat-ease-skripsi/
│
├── .github/
│   └── workflows/
│       └── ...                 # GitHub Actions CI/CD workflow
│
├── android/                    # Native Android project
│   ├── app/
│   └── ...
│
├── www/                        # Frontend web assets
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── ...
│
├── capacitor.config.json       # Capacitor configuration
├── package.json                # Node.js dependencies
├── package-lock.json           # Locked dependency versions
└── README.md                   # Project documentation
```

---

## 📷 Native Features & Permissions

### Camera Access

The application uses the device camera to capture images of cat skin for disease classification.

### 🖼️ Media Storage Access

Users can select existing images from their device gallery and submit them for classification.

### 🌐 Internet Access

Internet access is required because the application communicates with the cloud-hosted Flask API to perform AI inference.

---

## 🚀 Getting Started

Follow the steps below to run the CatEase Android application locally.

### 1. Prerequisites

Make sure the following tools are installed:

* **Node.js v18 or higher**
* **npm**
* **Android Studio**
* **Android SDK**
* **JDK** compatible with the Android Gradle configuration

You also need an Android emulator or a physical Android device for testing.

---

### 2. Clone the Repository

```bash
git clone https://github.com/Adivah12/aplikasi-cat-ease-skripsi.git
```

Navigate to the project directory:

```bash
cd aplikasi-cat-ease-skripsi
```

---

### 3. Install Dependencies

Install the required Node.js dependencies:

```bash
npm install
```

---

### 4. Sync the Web Assets

After installing the dependencies, synchronize the web application with the Android project:

```bash
npx cap sync android
```

This command copies the contents of the `www/` directory into the native Android project and updates Capacitor plugins.

---

### 5. Open the Android Project

Open the project in Android Studio:

```bash
npx cap open android
```

Once Android Studio is opened:

1. Wait for Gradle synchronization to finish.
2. Connect an Android device or start an emulator.
3. Select the target device.
4. Click **Run ▶** to launch the application.

---

## 🔌 API Integration

CatEase communicates with a cloud-hosted Flask API through a RESTful interface.

The general workflow is:

```text
┌──────────────────┐
│   CatEase App    │
│   Android Client │
└────────┬─────────┘
         │
         │ Image
         ▼
┌──────────────────┐
│    Flask REST    │
│       API        │
└────────┬─────────┘
         │
         │ Image Preprocessing
         ▼
┌──────────────────┐
│  CNN Inference   │
│      Model       │
└────────┬─────────┘
         │
         │ Prediction
         ▼
┌──────────────────┐
│ Classification   │
│     Result       │
└──────────────────┘
```

The API processes the submitted image and returns the predicted cat skin disease category to the mobile application.

### Classification Output

The API can return one of the following classes:

```text
Healthy
Scabies
Ringworm
Flea Allergy
```

---

## 🔄 CI/CD Workflow

This repository includes a **GitHub Actions** workflow for automatically building the Android APK.

The workflow is triggered when changes are pushed to the main repository.

### Workflow

```text
Developer Push
      │
      ▼
GitHub Repository
      │
      ▼
GitHub Actions
      │
      ├── Install Dependencies
      │
      ├── Sync Capacitor
      │
      ├── Setup Android Environment
      │
      ├── Build APK
      │
      ▼
Android APK Artifact
```

This automation simplifies the process of building the Android application and provides an APK artifact that can be downloaded from the GitHub Actions workflow run.

---

## 📱 Build APK Manually

If you want to build the APK locally, open the Android project:

```bash
npx cap open android
```

Or build directly using Gradle from the `android/` directory:

```bash
cd android
./gradlew assembleDebug
```

On Windows:

```bash
cd android
gradlew.bat assembleDebug
```

The generated APK can typically be found under:

```text
android/app/build/outputs/apk/debug/
```

---

## 🧪 Development Workflow

When making changes to the frontend application:

```bash
npm install
```

Modify the files inside:

```text
www/
```

Then synchronize the changes with Android:

```bash
npx cap sync android
```

Finally, open the Android project:

```bash
npx cap open android
```

### Quick Development Flow

```bash
# Install dependencies
npm install

# Sync web assets with Android
npx cap sync android

# Open Android Studio
npx cap open android
```

---

## 🎓 Academic Context

CatEase was developed as part of an undergraduate thesis at:

**Universitas Krisnadwipayana**
**Program Studi Teknik Informatika**

### Thesis Title

> **Analisis Perbandingan Kinerja Model Pre-Trained CNN Pada Aplikasi Mobile Untuk Klasifikasi Penyakit Kulit Pada Kucing**

The mobile application serves as the **Android client** for deploying and testing the image classification system in a real-world mobile environment.

---

## 👤 Author

**Aditya Vahreza**

**NIM:** 2270231057
**Program Studi:** Teknik Informatika
**Universitas Krisnadwipayana

---

## 📄 Project Status

🚧 **Academic / Undergraduate Thesis Project**

This repository is primarily intended for academic research, development, experimentation, and demonstration of the CatEase mobile application.

---

## ⭐ Acknowledgement

This project was developed as part of the author's undergraduate thesis and focuses on the implementation of an AI-based mobile application for cat skin disease classification.
