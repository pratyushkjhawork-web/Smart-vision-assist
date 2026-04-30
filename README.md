# Smart Vision Assist (Smart Glasses Simulation)

## 🚀 Overview
Smart Vision Assist is a smartphone-based assistive system designed to simulate smart glasses for visually impaired users by using the phone’s camera, sensors, and AI processing to provide real-time audio feedback about surroundings, objects, and navigation context — removing the need for expensive wearable hardware.

## 🧠 Problem Statement
Visually impaired individuals lack access to affordable, real-time navigation and environmental awareness tools, while existing smart glasses solutions are expensive and inaccessible to most users.

## 💡 Solution
This project converts a smartphone into a smart vision assistant by capturing live camera input, processing it using AI APIs, and converting the results into meaningful audio feedback through Text-to-Speech.

## ⚙️ How the System Works (End-to-End Flow)
The system operates as a continuous pipeline where the smartphone camera captures real-time frames and sends them to the Android application built in Kotlin. The mobile app processes user interaction and forwards the captured data via HTTP requests to a Python backend (FastAPI or Flask). The backend then communicates with AI services such as Gemini Vision API, OpenCV models, or cloud-based vision APIs to perform object detection, scene understanding, or contextual analysis. The processed response is structured and sent back to the mobile application, where it is converted into speech using the device’s Text-to-Speech engine, providing real-time audio guidance to the user.

## 🧩 System Components (Integrated View)
The Android application handles camera input, user interaction, API communication, and audio output. The backend acts as a processing layer that manages requests, integrates with AI services, and returns structured responses. The AI layer performs vision-based inference such as object detection and scene interpretation. Together, these components form a mobile-first assistive system where the smartphone acts as both the sensing and interaction device, while the backend enhances intelligence and processing capabilities.

## 🛠️ Tech Stack
- Kotlin (Android Development)
- FastAPI / Flask (Python Backend)
- Gemini Vision API / Google Vision API / OpenCV
- REST APIs for communication
- Android Text-to-Speech Engine

## ✨ Planned Features
- Real-time object detection
- Scene description and contextual awareness
- Voice-based interaction and feedback
- Navigation assistance using location APIs
- Emergency alert system integration
- Continuous frame processing with optimized latency

## 📂 Project Structure
smart-vision-assist/
├── android-app/
├── backend/
├── docs/
├── assets/
└── diagrams/

## 📊 Current Status
Planning and architecture design phase. Core system design is defined and development will begin incrementally.

## 🎯 Goal
To build an accessible, low-cost, and scalable assistive system that bridges the gap between modern AI capabilities and real-world usability for visually impaired users.

## 📌 Note
This project is currently in the design phase and will evolve through iterative development.