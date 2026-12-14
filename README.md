<p align="center">
  <img src="assets/cover.svg" alt="Kromiqa - AI photo editor for Android" width="100%">
</p>

# Kromiqa

An Android photo editor with AI tools, in Arabic and English. I built the Flutter app, the AI backend that runs on serverless GPUs, and a separate admin console ([KOPS](https://github.com/AhmedAljbry/KOPS)) to run the service.

**Status:** QA test build 1.0.28. A Google Play release is being prepared.

[**Download the latest APK**](https://github.com/AhmedAljbry/Kromiqa/releases/latest)

## What it does

| Tool | What it does |
|---|---|
| **Magic Eraser** | Paint over an object and it disappears. Runs the LaMa inpainting model on a GPU worker. |
| **Depth / Focus Blur** | Blurs the background behind the subject. Subject detection runs on the phone. |
| **Cut-out & Paste** | Cuts the subject out cleanly and places it on another background. |
| **Pro Filters** | Ready-made looks (portraits, golden hour, night, noir…) plus your own saved filters. |
| **Perspective Studio** | Straightens and fixes the perspective of a photo. |
| **Extract Text** | Reads text from a photo so you can copy it. |
| **Restore** | Cleans scratches from old photos. |
| **Credits & Premium** | Free credits each period, with Premium through Google Play. |

## How it works

<p align="center">
  <img src="assets/architecture.svg" alt="Kromiqa architecture" width="100%">
</p>

- **App:** Flutter, BLoC, ML Kit, Firebase (Auth, Messaging, Remote Config, Crashlytics, App Check), Google Play Billing, AdMob. Full RTL support.
- **API gateway:** a Cloudflare Worker that checks signed requests, keeps identity and credits in a database, stops duplicate submissions, and holds job images in temporary storage.
- **GPU workers:** Python on RunPod serverless GPUs, packaged with Docker. Includes a job queue, GPU admission control and usage telemetry.
- **Operations:** the [KOPS](https://github.com/AhmedAljbry/KOPS) admin app (users, credits, revenue, alerts, audit trail).

## About the code

This repository is a showcase. The source code is private because the app is a commercial product. I'm happy to give a live demo or walk through the code in an interview.

## Install the test build

1. Download the APK from [Releases](https://github.com/AhmedAljbry/Kromiqa/releases/latest).
2. Allow installing apps from your browser or file manager.
3. Open the APK and install.

---

Built by **Ahmed Algabri** · [LinkedIn](https://www.linkedin.com/in/ahmed-algabri) · [GitHub](https://github.com/AhmedAljbry)
