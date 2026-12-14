# 🏃 Fake Step Writer — Android Health Connect Step Data Tool

**Fake Step Writer** is an independent, open-source Android application built with Kotlin. It demonstrates how an Android app can create and read step-count records through **Google Health Connect**.

The project is intended for Android development, API experimentation, and testing workflows that consume Health Connect step data. It is not an official fitness tracker and does not measure physical activity.

> **Important:** Records created by this app are programmatically generated test data, not evidence that a person actually walked those steps. Do not use generated records to misrepresent physical activity or claim rewards, discounts, or other benefits.

---

## ✨ Features

- **Custom Step Count** — Enter a step count and write it to Health Connect.
- **Distributed Sessions** — Splits the requested count across multiple time-based records.
- **Read & Verify** — Read today's step total from Health Connect.
- **Time-Aware Writing** — Creates records only for elapsed time periods and avoids future timestamps.
- **No Root Required** — Uses Android's Health Connect APIs on supported devices.
- **Free to Use** — No ads, subscription, or sign-up.

## 📥 Download APK

[![GitHub Release](https://img.shields.io/github/v/release/ayshishannidhya/fake-step-writer?style=for-the-badge&logo=android&color=3DDC84)](https://github.com/ayshishannidhya/fake-step-writer/releases/latest)

👉 **[Download the latest APK](https://github.com/ayshishannidhya/fake-step-writer/releases/latest/download/Fake-Step-Writer-v1.0.0.apk)** (Android only)

You can also browse all versions on the [Releases page](https://github.com/ayshishannidhya/fake-step-writer/releases).

## 🚀 How to Use

1. Download and install the APK on a supported Android device.
2. Install [Health Connect](https://play.google.com/store/apps/details?id=com.google.android.apps.healthdata) if it is not already available.
3. Open Fake Step Writer.
4. Grant the Health Connect permissions requested by the app.
5. Enter a step count and use **Write Steps to Health Connect**.
6. Use **Read Today's Steps** to inspect the step data available for the current day.

**Use generated records only for development, testing, and experimentation on data you are authorized to modify.** Do not present them as genuine activity or use them to bypass a service's eligibility, rewards, or verification rules.

## 📱 Screenshots

The app includes:
- A dark-themed interface
- A step-count input field
- Write and read actions
- Status feedback

## 🛠️ Requirements

- Android 14 or higher (API 34+)
- [Health Connect](https://play.google.com/store/apps/details?id=com.google.android.apps.healthdata)
- Health Connect permissions granted by the user

## 💡 Example Use Cases

- Learning how to integrate Health Connect into an Android application
- Testing app behavior with generated step-count records
- Debugging Health Connect read and write flows
- Exploring permission handling and time-based health records

## 🏗️ Building from Source

### Prerequisites

- JDK 17
- Android SDK (API 35)

### Build

```bash
./gradlew assembleDebug
```

The APK will be generated at:

```
app/build/outputs/apk/debug/app-debug.apk
```

## 📦 Tech Stack

- **Language:** Kotlin
- **UI:** Android XML Views
- **Health API:** [AndroidX Health Connect Client](https://developer.android.com/health-and-fitness/guides/health-connect) v1.1.0-alpha07
- **Min SDK:** 34 (Android 14)
- **Target SDK:** 35 (Android 15)

## 📄 Permissions

The app requests the following Health Connect permissions:

- `android.permission.health.READ_STEPS`
- `android.permission.health.WRITE_STEPS`

Permissions are requested so the app can read and write step-count records through Health Connect. Users should review the permissions and grant only what they are comfortable allowing.

## ⚠️ Disclaimer

- Fake Step Writer is an independent open-source project. It is **not affiliated with, endorsed by, or associated with Google, Lenskart, Samsung, or any other company**.
- All product and company names are trademarks of their respective owners.
- This application creates programmatic step-count records. Such records do not establish that the corresponding physical activity took place.
- Do not use this application to deceive another service, misrepresent health or fitness activity, or obtain rewards or benefits contrary to a service's rules.
- Use the app only on devices and data you are authorized to access and modify.
- The software is provided **"AS IS"**, without warranties of any kind. You are responsible for your use of the application and for complying with applicable laws and third-party terms.

## 👨‍💻 Author

**Made by Ayshi Shannidhya Panda (Ankit)**

## 📜 License

This project is open source and available for personal use.
