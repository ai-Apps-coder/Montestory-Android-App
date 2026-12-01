# Montestory AI Mobile Client

<p>
  <img src="https://img.shields.io/badge/Framework-React_Native_%26_Expo-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native and Expo"/>
  <img src="https://img.shields.io/badge/Language-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Backend-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/AI-Gemini_API-4285F4?style=for-the-badge&logo=google-gemini&logoColor=white" alt="Gemini API"/>
</p>

This repository contains the public mobile client showcase for the **Montestory AI Creative Suite**, built with **React Native**, **Expo**, and **TypeScript** (`App.mobile.tsx`, `app.json`) to create personalized, animated story experiences from mobile devices.

---

## Project Context

This mobile client is part of the **Montestory** multimodal generative AI showcase under **[AI Apps Studio](https://github.com/ai-Apps-Studio)**, the applied AI R&D lab of **Ioan Ciprian Popa** ([`@ai-Apps-coder`](https://github.com/ai-Apps-coder)) -- Managing Partner & Chief Compliance Architect at **[Vantages Applied AI](https://github.com/vantages-ai)** ([`vantages.app`](https://vantages.app)).

While this repository showcases the mobile client code, the full web studio and serverless AI orchestration architecture are showcased in [`ai-Apps-Studio/Montestory-Showcase`](https://github.com/ai-Apps-Studio/Montestory-Showcase).

---

## Core Capabilities

- **AI-Powered Story Generation:** Sends user story themes to the serverless Firebase Cloud Functions backend powered by Google Gemini and Vertex AI services.
- **Guided Creation Flow:** Multi-screen navigation (`@react-navigation/native`) for creating, previewing, and managing generated story scenes.
- **Shared Firebase Integration:** Connects to Firebase Auth and Cloud Functions endpoints configured via a local `google-services.json` (copy `google-services.json.example` for local builds; live credentials are never committed).

---

## Technology Stack

- **Mobile Framework:** React Native (`0.74`) & Expo (`~51.0`)
- **Language:** TypeScript (`App.mobile.tsx`, `src/`)
- **Navigation:** React Navigation (`@react-navigation/native`, `@react-navigation/native-stack`)
- **Backend & AI Client:** Firebase SDK (`firebase`) consuming Gemini & Vertex AI Cloud Functions endpoints

---

> *Portfolio Showcase Notice: This repository is a historical R&D showcase and is not actively maintained as a standalone production app. For current enterprise AI governance infrastructure (`VOS` & `Acta CMS`), visit [`https://vantages.app`](https://vantages.app) or [`https://github.com/vantages-ai`](https://github.com/vantages-ai).*
