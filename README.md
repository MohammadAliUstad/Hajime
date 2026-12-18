<div align="center">

<h1>Hajime</h1>

</div>

---

## Overview

Hajime takes you from your first hiragana to reading kanji at every JLPT level, from N5 to N1. A guided Learn path introduces new characters a little at a time, spaced repetition brings them back just before you'd forget, and short theory lessons explain the grammar in between.

Stuck on something? Ask Sensei, the built-in AI tutor. Sign in to keep your progress synced across devices.

Hajime is built with Kotlin Multiplatform and Compose Multiplatform, for Android and iOS.

---

## ✨ Key Features

### Learn
- **Kana:** Hiragana and katakana, with quizzes until they stick.
- **Kanji, N5 to N1:** Every JLPT level, with meanings, readings, pronunciation and example words.
- **Guided Learn Path:** A path map that tells you what to learn next, with mastery ranks for each section.
- **Grammar Theory:** Short beginner lessons on how Japanese works.

### Review
- **Spaced Repetition:** Reviews come back at the right time, so you remember for longer.
- **Lessons & Quizzes:** Learn a few new characters at a time, then test yourself.
- **Insights:** See your progress, your streak and what's due next.

### Sensei
- **AI Tutor:** Ask Sensei about a kanji, a word or a sentence and get an answer in plain language.

### Make It Yours
- **Profile & Ranks:** Climb the ranks as you learn, and make your own meishi (name card), with your name in kanji.
- **Appearance:** Colour themes in Light or Dark mode, with a Japanese visual design throughout.
- **Daily Reminders:** One reminder a day at the time you pick.

### Accounts & Your Data
- **Cloud Sync:** Sign in with email or Google to back up your progress and use it on more than one device.
- **Subscriptions:** Optional plans for more Sensei questions, through Google Play.

---

## Technical Architecture

Hajime is a modular Kotlin Multiplatform app that shares its screens and logic between Android and iOS.

```text
Language:             Kotlin (Multiplatform)
UI Framework:         Compose Multiplatform (Material 3)
Platforms:            Android, iOS
Architecture:         MVVM, modular
Dependency Injection: Koin
Local Database:       Room
Networking:           Ktor
Backend Services:     Firebase (Auth, Firestore, Cloud Functions)
AI:                   Gemini, through Cloud Functions
Animations:           Lottie
In-App Purchases:     Google Play Billing
Min / Target SDK:     24 (Android 7.0) / 37
```

### Project Layout

```text
androidApp            Android entry point: Application, MainActivity, splash, R8 rules
shared                Screens, navigation and DI wiring; the "Shared" framework on iOS
core/
  common              Logging, time helpers, app constants and links, release feature switches
  designsystem        Theme, colour schemes, fonts, design tokens, reusable Compose components
  learning            Kana/kanji content, curriculum, quizzes, SRS, progress, Japanese text engine
  data                Auth, cloud sync, settings, reminders, billing, Sensei API and quota, TTS
  database            Room database: entities, DAOs, migrations, schemas
  notifications       Daily reminders (AlarmManager on Android, UserNotifications on iOS)
iosApp                Xcode project that embeds :shared
functions             Firebase Cloud Functions (Sensei's backend)
tools                 Generators for the bundled kanji and dictionary data
```

Dependencies only point downwards: `shared` → `data` → `learning` → `database`, with `common` at the bottom and `designsystem` used by `shared` only.

### Tech Stack

* **Kotlin Multiplatform** - One codebase for Android and iOS.
* **Compose Multiplatform** - Declarative UI toolkit, shared across platforms.
* **Material 3** - Latest Material Design system for beautiful, accessible UIs.
* **MVVM Architecture** - Separation of concerns for maintainable code.
* **Room Database** - Progress and reviews, stored on the device.
* **Ktor** - Calls to Firebase and Sensei's backend.
* **Firebase** - Sign-in, cloud sync, and Cloud Functions that run Sensei.
* **Coroutines & Flow** - Asynchronous programming made simple.
* **Lottie** - Animated illustrations.
* **Google Play Billing** - Optional subscriptions.

---

## 📄 License

Copyright © Yugen Tech. All rights reserved. The source code is private and is not included in this repository.

---

## 🙏 Credits

- Kanji and dictionary data from KANJIDIC, JMdict, KRADFILE, Tatoeba, Kanji alive, Kanjium and JmdictFurigana. Data adapted from CC BY-SA sources (`KanjiExtrasData.kt`, `JapaneseDictionaryData.kt`, `KanjiData.kt`) remains CC BY-SA 4.0 as data; this does not extend to the app's code.
- Fonts under the SIL Open Font License 1.1
- Every library, font and data source is credited in the app under About → Attributions

---

## Contact

Found a bug or have an idea? [Open an issue](https://github.com/MohammadAliUstad/Hajime/issues) or [send an email](mailto:mohammadaliustad@gmail.com).

Hajime is made by [Mohammad Ali Ustad](https://github.com/MohammadAliUstad) under [Yugen Tech](https://play.google.com/store/apps/developer?id=Yugen+Tech).
