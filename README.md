<div align="center">

<img src="docs/app-icon.png" width="150" alt="Multi-Language Support App icon" />

# 🌐 Multi-Language Support App

### Module 1 · Hands-on 2 — Mobile Application Development using Android

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)](https://developer.android.com/studio)
[![Material 3](https://img.shields.io/badge/Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io/)
[![Languages](https://img.shields.io/badge/Languages-4-9333EA?style=for-the-badge)](#)

**One app, four languages.** English, తెలుగు (Telugu), हिन्दी (Hindi) and Español (Spanish) — powered by Android string resources and resource qualifiers, exactly the way real internationalized apps are built.

**By ROHITH YALLA**

</div>

---

## 🎬 Demo

<div align="center">

<img src="docs/demo.gif" width="320" alt="Demo of the Multi-Language Support App" />

**▶️ [Watch the full demo video (MP4)](docs/demo.mp4)**

| English | తెలుగు | हिन्दी | Español |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/01-english.png" width="220" /> | <img src="docs/screenshots/02-telugu.png" width="220" /> | <img src="docs/screenshots/03-hindi.png" width="220" /> | <img src="docs/screenshots/04-spanish.png" width="220" /> |

<sub>Running on a real Android phone.</sub>

</div>

---

## 📖 About

This is **Hands-on 2** from **Module 1: Introduction to Android Development** — an introduction to **internationalization (i18n)**. Every word on screen — title, greeting, welcome message, buttons, feature list and even the quote — comes from string resources. Nothing is hard-coded in the layout or Kotlin code.

| Language | Resource folder | Greeting |
| --- | --- | --- |
| English | `values/` | Hello, ROHITH YALLA! 👋 |
| తెలుగు (Telugu) | `values-te/` | హలో, ROHITH YALLA! 👋 |
| हिन्दी (Hindi) | `values-hi/` | नमस्ते, ROHITH YALLA! 👋 |
| Español (Spanish) | `values-es/` | ¡Hola, ROHITH YALLA! 👋 |

## ✨ Highlights

- **4 languages** — English, Telugu, Hindi, Spanish
- **Resource qualifiers** — Android auto-selects translations from the device locale
- **In-app language switcher** — choice saved and restored on next launch
- **Instant transform** — the whole UI switches language immediately

## 📁 Project Structure

```text
multi-language-support-app/
├── app/src/main/
│   ├── java/module1/handson2/multilanguagesupportapp/
│   │   └── MainActivity.kt          # Language switcher logic
│   ├── res/
│   │   ├── layout/activity_main.xml # Multi-language UI
│   │   ├── values/strings.xml       # English
│   │   ├── values-te/strings.xml    # Telugu
│   │   ├── values-hi/strings.xml    # Hindi
│   │   └── values-es/strings.xml    # Spanish
│   └── AndroidManifest.xml
├── docs/
│   ├── app-icon.png
│   ├── demo.gif
│   ├── demo.mp4
│   └── screenshots/
├── settings.gradle.kts
└── README.md
```

## ▶️ How to Run

1. Clone: `git clone https://github.com/rohithyalla718-pixel/multi-language-support-app.git`
2. Open in **Android Studio**
3. Connect an Android phone or start an emulator
4. Click **Run ▶**

## 📚 What I Learned

- Internationalization (i18n) with string resources
- Resource qualifiers (`values-te`, `values-hi`, `values-es`)
- Saving user language preference across launches

## 👨‍💻 Author

**ROHITH YALLA** — [@rohithyalla718-pixel](https://github.com/rohithyalla718-pixel)
