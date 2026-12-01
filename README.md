<div align="center">

<img alt="FacePlugin" src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/brand/logo.png" width="380"/>

# Face Liveness Detection SDK — Fully On-Premise

### Passive and active anti-spoofing that blocks printed photos, screen replays, 3D masks and deepfakes

**On-device and on-premise face liveness detection (PAD) for Android, iOS, Flutter, React Native, .NET MAUI, Ionic, Windows and Docker. No cloud, no per-check fees, and no face images leaving your infrastructure.**

<a href="https://faceplugin.com/"><img src="https://img.shields.io/badge/Website-faceplugin.com-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="FacePlugin face liveness detection SDK"></a>
<a href="https://doc.faceplugin.com/"><img src="https://img.shields.io/badge/Docs-doc.faceplugin.com-0A66C2?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Face liveness detection SDK documentation"></a>
<a href="https://hub.docker.com/u/faceplugin"><img src="https://img.shields.io/badge/Docker%20Hub-faceplugin-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="FacePlugin Docker images"></a>
<a href="https://faceplugin.com/contact-us/"><img src="https://img.shields.io/badge/Request-License%20%26%20Demo-FF6F00?style=for-the-badge" alt="Request a face liveness detection SDK license"></a>

`passive liveness` · `active liveness` · `ISO/IEC 30107-3 tested` · `presentation attack detection` · `deepfake detection` · `100% offline`

</div>

---

## What this repository is

This is the **product hub** for the FacePlugin **Face Liveness Detection SDK** — standalone anti-spoofing, with no enrollment and no 1:N search. Pick your platform below and clone that repository; each one is a runnable demo app with the SDK already wired in.

## Two ways to check a face

| Mode | What the user does | What you get back |
| ---- | ------------------ | ----------------- |
| **Passive** | Nothing. The engine scores a single frame. | A liveness score — **0.5 or higher** is Real |
| **Active** | Clears an anti-spoofing gate, then a shuffled sequence of actions | The gate score plus every challenge outcome |

The active flow runs the passive gate **first**. Below the threshold the attempt ends there and **no challenge is asked** — a printed photo or a replayed video is never invited to blink. The challenges themselves (blink, smile, turn left or right, look up or down) are shuffled per attempt, so their order cannot be predicted and replayed.

Active liveness is **mobile only**. The Windows and Docker servers score one JPEG and are passive only.

## Screenshots

| Active (mobile) | Passive (mobile) |
| --------------- | ---------------- |
| <p align="center"><img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/face-liveness/mobile/active_result.png" alt="FacePlugin Face Liveness — Active liveness result: anti-spoofing gate and challenges passed" width="220"/></p> | <p align="center"><img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/face-liveness/mobile/passive.png" alt="FacePlugin Face Liveness — Passive liveness: live camera anti-spoofing with liveness, quality and pose" width="220"/></p> |

<p align="center">
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/face-liveness/desktop/demo-ui.png" width="720" alt="FacePlugin Face Liveness demo — Real/Spoof result with score and Pass"/>
</p>

## Choose your platform

| Platform | Repository | Modes |
| -------- | ---------- | ----- |
| **Android** | [FaceLivenessDetection-Android](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Android) | Passive + active |
| **iOS** | [FaceLivenessDetection-iOS](https://github.com/Faceplugin-ltd/FaceLivenessDetection-iOS) | Passive + active |
| **Flutter** | [FaceLivenessDetection-Flutter](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Flutter) | Passive + active |
| **React Native** | [FaceLivenessDetection-ReactNative](https://github.com/Faceplugin-ltd/FaceLivenessDetection-ReactNative) | Passive + active |
| **.NET MAUI** | [FaceLivenessDetection-DotNet-MAUI](https://github.com/Faceplugin-ltd/FaceLivenessDetection-DotNet-MAUI) | Passive + active |
| **Ionic Capacitor** | [FaceLivenessDetection-Ionic-Capacitor](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Ionic-Capacitor) | Passive + active |
| **Ionic Cordova** | [FaceLivenessDetection-Ionic-Cordova](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Ionic-Cordova) | Passive + active |
| **Windows** | [FaceLivenessDetection-Windows](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Windows) | Passive (HTTP API) |
| **Linux / Docker** | [FaceLivenessDetection-Docker](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Docker) | Passive (HTTP API) |

> **Open source:** [Open-Source-Face-Liveness-Detection-SDK](https://github.com/Faceplugin-ltd/Open-Source-Face-Liveness-Detection-SDK) — the free, open-source liveness SDK.

## Attacks it detects

Printed photos · photo and video screen replays · 3D and resin masks · deepfake-style video

## Evaluation

Internal PAD evaluation following **ISO/IEC 30107-3**, passive mode at the default threshold of **0.5**, against four presentation attack instrument species: printed photo, screen replay (photo), screen replay (video) and a painted 3D resin mask.

| Measure | Phone (on-device) | Server (HTTP API) |
| ------- | ----------------- | ----------------- |
| **BPCER** — a real face rejected | **0.75%** | **0.75%** |
| **APCER** — an attack accepted | **0%** | **0%** |

At this operating point both platforms accepted **no attack presentation** (**APCER 0%**) and rejected **0.75%** of genuine presentations (**BPCER**). Both rates move with the threshold.

> This is an internal FacePlugin QA evaluation, not an independent laboratory result. These figures are **not** an iBeta certification claim. A 0% APCER means no acceptance was *observed* among the attack presentations in this run. Ask us for the full PAD report, or for a run at your own threshold on the devices you plan to ship.

## Quick start

```bash
docker pull faceplugin/face-liveness:latest
```

The server exposes `POST /api/liveness` on port **8093** — send one RGB JPEG, get back a score and a Real / Spoof verdict. On mobile, clone the platform repository above, place the engine from its Releases page, and run the demo on a physical phone.

Full setup and API reference: **[doc.faceplugin.com](https://doc.faceplugin.com/)**.

## Other FacePlugin products

| Product | Hub | Use it when |
| ------- | --- | ----------- |
| **Face Recognition** | [Face-Recognition-SDK](https://github.com/Faceplugin-ltd/Face-Recognition-SDK) | You need 1:1 verification or 1:N identification as well |
| **ID Document Recognition** | [ID-Document-Recognition-SDK](https://github.com/Faceplugin-ltd/ID-Document-Recognition-SDK) | Passport, driving licence and ID card OCR, MRZ and barcode |

Combine all three for a complete **eKYC** flow: read the document, confirm it is genuine, check the selfie is a live person, then match that selfie to the document photo.

## Frequently asked questions

<details>
<summary><b>What is the difference between passive and active liveness?</b></summary>

Passive liveness scores a frame with no user interaction at all. Active liveness asks the user to perform a short sequence of actions. FacePlugin ships both on mobile, and the active flow gates on the passive score first.
</details>

<details>
<summary><b>Which should I use?</b></summary>

Passive when a refused genuine user is the expensive outcome and you want zero friction. Active when you need replay resistance that a single frame cannot give you. They are not exclusive — the active flow reports both results.
</details>

<details>
<summary><b>Does it detect deepfakes?</b></summary>

Yes, as one class of presentation attack alongside printed photos, screen replays and masks.
</details>

<details>
<summary><b>Does it do face recognition too?</b></summary>

No. This product is anti-spoofing only, with no enrollment and no 1:N search. For recognition plus liveness, use the [Face Recognition SDK](https://github.com/Faceplugin-ltd/Face-Recognition-SDK).
</details>

<details>
<summary><b>Does liveness detection work offline?</b></summary>

Yes. Licensing is offline and inference runs entirely on the device or on your own server.
</details>

<details>
<summary><b>What score counts as a real face?</b></summary>

0.5 or higher. That is the default on every platform, and also the default gate threshold for the active flow.
</details>

## Support

| | |
| --- | --- |
| 🌐 Website | [faceplugin.com](https://faceplugin.com) |
| 📘 Documentation | [doc.faceplugin.com](https://doc.faceplugin.com) |
| 🤗 Hugging Face | [FacePlugin-Ltd](https://huggingface.co/FacePlugin-Ltd) |
| 🐳 Docker Hub | [faceplugin](https://hub.docker.com/u/faceplugin) |
| ✉️ Email | [info@faceplugin.com](mailto:info@faceplugin.com) |
| 💬 Telegram | [@FacePluginSupport](https://t.me/FacePluginSupport) |
| 📱 WhatsApp | [+1 (469) 278-4822](https://wa.me/14692784822) |

<div align="center">
<sub><b>Keywords:</b> face liveness detection SDK · passive liveness · active liveness · face anti-spoofing · presentation attack detection · PAD · ISO/IEC 30107-3 · deepfake detection · spoof detection · printed photo attack · screen replay attack · 3D mask attack · biometric authentication · identity verification · eKYC · KYC · fraud prevention · on-premise liveness · offline anti-spoofing · Android · iOS · Flutter · React Native · .NET MAUI · Ionic · Windows · Linux · Docker</sub>
</div>
