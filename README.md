# Montestory AI Android App

<p>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android" alt="Platform Android"/>
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin" alt="Language Kotlin"/>
  <img src="https://img.shields.io/badge/AI-Gemini_API-4285F4?style=for-the-badge&logo=google-gemini" alt="Gemini API"/>
</p>

This repository contains the public source code for the **Montestory AI Android App**, a tool that allows users to create personalized, animated story videos directly from their mobile devices.

---

## 🏛️ Project Context

This application is the public-facing mobile client of the larger **Montestory** ecosystem, developed by **[ai-Apps-Studio](https://github.com/ai-Apps-Studio)**.

While this repository showcases the Android client-side implementation, the complete project—including the backend services, AI orchestration, and the premium web platform—is managed in a private monorepo. This separation allows me to share my mobile development skills while protecting the core intellectual property of the ecosystem.

➡️ **To see my full profile and other projects, visit [github.com/ai-Apps-coder](https://github.com/ai-Apps-coder).**

## ✨ Core Features

*   **AI-Powered Story Generation:** Users can input a simple theme, and the app communicates with a backend service to generate a complete storyboard.
*   **Step-by-Step Creation Flow:** A guided, user-friendly interface for creating and editing story scenes.
*   **Video & SEO Package Generation:** The app orchestrates the creation of a final MP4 video and a package of YouTube-optimized SEO metadata (titles, descriptions, tags).
*   **Secure Backend Communication:** All intensive AI tasks are handled by a secure Firebase Cloud Functions backend, which this client communicates with.

## 🛠️ Technology Stack

This project demonstrates proficiency in:

*   **Mobile Development:** Native Android development with Kotlin and Jetpack Compose.
*   **Asynchronous Programming:** Coroutines for managing background tasks and API calls.
*   **Networking:** Retrofit (or similar) for communicating with a secure RESTful backend.
*   **Architecture:** MVVM (Model-View-ViewModel) pattern for a clean and scalable codebase.
*   **AI Integration:** Consuming APIs from a backend powered by Google's Gemini and other Vertex AI services.

---

*This repository is for portfolio and demonstration purposes. It may not contain the latest production code or backend logic.*
