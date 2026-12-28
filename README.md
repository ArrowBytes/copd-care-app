# COPD Care App

**A mobile companion for people living with Chronic Obstructive Pulmonary Disease.**

![React Native](https://img.shields.io/badge/React_Native_0.76-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo_SDK_52-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Google Maps](https://img.shields.io/badge/Google_Places_API-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

---

## Overview

A cross-platform app that helps COPD patients manage their condition day to day: log symptoms and see trends, practise guided breathing exercises, find nearby doctors, call for help in an emergency and talk to other patients in real time.

## Screenshots

<p>
  <img src="./screenshots/entry.jpeg" alt="Welcome" width="160" />
  <img src="./screenshots/login.jpeg" alt="Login" width="160" />
  <img src="./screenshots/dashboard.jpeg" alt="Dashboard" width="160" />
  <img src="./screenshots/symptom.jpeg" alt="Symptom tracker" width="160" />
  <img src="./screenshots/exercise.jpeg" alt="Breathing exercises" width="160" />
</p>
<p>
  <img src="./screenshots/emergency.jpeg" alt="Emergency contact" width="160" />
  <img src="./screenshots/doctors.jpeg" alt="Nearby doctors" width="160" />
  <img src="./screenshots/community.jpeg" alt="Community chat" width="160" />
  <img src="./screenshots/profile.jpeg" alt="Profile" width="160" />
</p>

## Features

- **Authentication:** email sign-up, login and an editable profile (Firebase Auth + Firestore).
- **Symptom tracker:** log daily symptoms, review or delete entries, and see a weekly bar chart. Stored on-device with AsyncStorage.
- **Breathing exercises:** pursed-lip, diaphragmatic and deep breathing, and controlled coughing, each with instructions and a video.
- **Nearby doctors:** device location + Google Places API to list doctors within 5 km, with ratings, photos and directions.
- **Emergency contact:** one-tap call button on the dashboard.
- **Community chat:** real-time group chat synced through Firestore.

## Tech stack

| Layer | Technology |
|---|---|
| App | React Native 0.76, Expo SDK 52, Expo Router, TypeScript |
| Backend | Firebase Authentication, Cloud Firestore |
| Storage | AsyncStorage |
| Location | expo-location, Google Places API |
| Charts | react-native-chart-kit |

## Getting started

### Prerequisites

- Node.js 18+
- [Expo Go](https://expo.dev/go) on a phone, or an Android / iOS simulator
- A Firebase project with Email/Password Auth and Firestore enabled
- A Google Cloud API key with the Places API enabled
- An OpenWeather API key, for the weather card

### Installation

```bash
git clone https://github.com/ArrowBytes/copd-care-app.git
cd copd-care-app
npm install
cp .env.example .env        # add your Firebase, Google and OpenWeather keys
npx expo start
```

Scan the QR code with Expo Go, or press `a` / `i` for a simulator.

## Project structure

```
app/
  index.tsx, auth.tsx          welcome, login and registration
  dashboard.tsx                home
  symptoms.tsx                 symptom tracker and weekly chart
  exercise.tsx, *-breathing.tsx, controlled-coughing.tsx
  doctors.tsx                  nearby doctors
  community-chat.tsx           real-time chat
  profile.tsx                  user profile
  firebase.tsx                 Firebase setup (reads .env)
components/, constants/, hooks/
screenshots/
```

## Disclaimer

A personal project for education and self-tracking. Not a medical device and not a substitute for professional medical advice.

---

<sub>Built by <a href="https://github.com/ArrowBytes">Pramath Ram</a> · <a href="https://linkedin.com/in/pramathram">LinkedIn</a> · <a href="mailto:rampramath@gmail.com">Email</a></sub>
