# Privacy Policy — Verline

**Effective Date:** December 24, 2026  
**Publisher:** Meowing Studio ("we", "our", or "us")  
**App:** Verline: French Reading (iOS and macOS)  
**Contact:** verline.support@gmail.com

---

## 1. Overview

Verline is a French cultural reading and vocabulary study app designed to respect your privacy. We do not sell your personal data, we do not run third-party advertising networks, and we do not embed third-party behavioral analytics SDKs.

This Privacy Policy explains what information Verline stores locally on your device, what syncs via your personal Apple iCloud account, how optional on-device voice recordings are handled, and what limited text is sent to third-party AI inference providers when you actively invoke optional online study features.

---

## 2. Information Stored on Your Device and in Your Private iCloud

By default, Verline stores your learning state locally on your device and, when iCloud is enabled on your Apple ID, syncs it across your own Apple devices using **Apple CloudKit Private Database**:

- **Reading progress & library items:** Curated French essays you have opened, reading completion state, and articles you choose to import.
- **Vocabulary & spaced review (SRS):** Words and phrases you save, Echo practice progress, and review schedules.
- **Preferences:** Your chosen reading level (A2–C1), speech rate, and day/night appearance setting.

**We cannot read your iCloud Private Database.** Meowing Studio has no access to your Apple ID, your private reading library, or your personal review history stored in CloudKit.

### Optional On-Device Voice Recording (Echo Practice)
When you choose to record your voice during Echo practice to compare rhythm by ear, the recording is processed **strictly on your device** and is deleted automatically when you advance or leave the screen. Voice recordings are never uploaded to Meowing Studio or any third-party server.

---

## 3. Third-Party AI Processing (On-Demand Only)

Curated French essays, curated 12-item practice sets, bundled offline audio, and the bundled offline French dictionary operate **offline without sending data to external servers**.

When you **explicitly initiate** an optional AI-assisted action, Verline sends only the minimum necessary text to an AI processing service to return a response:

| User Action | Data Sent | Purpose |
|---|---|---|
| **In-Context Deep Dive / Arbitrary Word Explanation** (for words/contexts not cached locally) | The selected French word/phrase and its surrounding sentence | Generate an English contextual explanation and grammar note |
| **Echo / Recall Writing Feedback** | Your typed French/English sentence or summary and the reference article context | Return concise learning feedback |
| **Personal Text Import** | The French text you explicitly paste or import | Segment paragraphs and extract study glosses/questions for your private library |

### AI Inference Providers
- Optional online AI requests may be processed by **DeepSeek** (`api.deepseek.com`) or **Alibaba Cloud Qwen / DashScope** (`dashscope.aliyuncs.com`) and may be routed through a Meowing Studio security proxy (such as Cloudflare Workers) solely for authentication and rate limiting.
- **Important notice on imported text:** Please do not import confidential, sensitive, or personally identifiable information (such as private legal, medical, or financial documents) when using AI-assisted import or feedback features.

---

## 4. Audio Playback & Network Requests

- All curated French essays and spoken word/sentence clips included in Verline are bundled directly in the app for offline playback without network requests.
- If optional supplemental audio updates are downloaded from a content delivery network (such as Cloudflare R2), standard HTTP request logs (such as IP address and requested file path) may be temporarily processed by the CDN to deliver files and prevent abuse.
- Where bundled audio is not available (such as user-imported text), Verline uses Apple's on-device **AVSpeechSynthesizer**, which does not transmit data to Meowing Studio servers.

---

## 5. Payments & Subscriptions

Purchases of **Verline Pro** subscriptions are processed entirely by **Apple In-App Purchase (StoreKit)**. Meowing Studio does not collect, process, or store your credit card number or billing address. We receive only anonymous transaction entitlement status from Apple to unlock Pro features on your devices.

---

## 6. Children's Privacy

Verline is designed for adult learners (ages 16+) and is not directed at children under 13 (or the applicable minimum age in your jurisdiction). We do not knowingly collect personal information from children.

---

## 7. Your Rights & Data Deletion (GDPR / UK GDPR / CCPA / PIPEDA)

Depending on where you live, you have the right to access, correct, export, or delete your personal data:
- **On-device & iCloud data:** You can delete imported articles or saved words directly inside Verline, uninstall the app to remove local data, and manage or delete Verline's CloudKit container in **iOS/macOS Settings → Apple Account → iCloud**.
- **Inquiries:** For any privacy request or question, contact **Meowing Studio** at `verline.support@gmail.com`.

---

## 8. Changes to This Policy

We may update this Privacy Policy as Verline evolves. Any material changes will be reflected by updating the Effective Date above and within the app.

