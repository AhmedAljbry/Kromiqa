# Kromiqa — AI Photo Editor

A bilingual (Arabic/English) Android photo editor built with **Flutter**, with its own AI backend on serverless GPUs.

**⬇ [Download the latest Android APK](https://github.com/AhmedAljbry/Kromiqa/releases/latest)** — current build: QA test 1.0.28 (Google Play release in preparation).

## What it does
- **Object removal:** paint over anything and it disappears (LaMa inpainting).
- **Smart background blur:** detects the subject on-device and blurs the rest.
- **Subject cut-out:** copy a person or object and paste it elsewhere.
- **Filters and perspective tools.**
- Arabic and English, with full RTL support.

## How it's built
| Part | Stack |
| :--- | :--- |
| Mobile app | Flutter, BLoC, go_router, ML Kit (on-device segmentation), Firebase (Auth, Firestore, Remote Config, Crashlytics, FCM), Google Play Billing, AdMob |
| AI backend | Python FastAPI running the LaMa model on RunPod serverless GPUs; handles 60-megapixel images without downscaling |
| Gateway | Cloudflare Workers with HMAC auth, rate limiting, D1 and R2 storage |
| Operations | Separate Flutter admin console with MFA for GPU queues, users, subscriptions, and revenue |

Source code is private. A live demo or code walkthrough is available on request.

## Install
1. Download the APK from [Releases](https://github.com/AhmedAljbry/Kromiqa/releases/latest).
2. Open it on your Android phone and allow "Install unknown apps" if asked.

---
Built by **Ahmed Algabri** · [LinkedIn](https://www.linkedin.com/in/ahmed-algabri/) · [GitHub](https://github.com/AhmedAljbry) · [Portfolio](https://www.ahmedalgabri.com/)
