# Privacy Policy — Texere

**Effective Date:** December 17, 2026  
**Publisher:** Meowing Studio ("we", "our", or "us")  
**App:** Texere: French Reading (iOS and macOS)  
**Contact:** `privacy@texere.app` *(update before App Store submission if using another support domain)*

---

## 1. Overview

Texere is a French cultural reading and vocabulary study app designed to respect your privacy. We do not sell your personal data, we do not run third-party advertising networks, and we do not embed third-party behavioral analytics SDKs.

This Privacy Policy explains what information Texere stores locally, what syncs via your personal Apple iCloud account, and what limited text is sent to third-party AI inference providers when you actively invoke AI-assisted study features.

---

## 2. Information Stored on Your Device and in Your Private iCloud

By default, Texere stores your learning state locally on your device and, when iCloud is enabled on your Apple ID, syncs it across your own Apple devices using **Apple CloudKit Private Database**:

- **Reading progress & library items:** Curated French essays you have opened, reading completion state, and articles you choose to import.
- **Vocabulary & spaced review (SRS):** Words and phrases you save, Echo practice progress, and review schedules.
- **Preferences:** Your chosen reading level (A2–C1), speech rate, and day/night appearance setting.

**We cannot read your iCloud Private Database.** Meowing Studio has no access to your Apple ID, your private reading library, or your personal review history stored in CloudKit.

---

## 3. Third-Party AI Processing (On-Demand Only)

Curated French essays, curated 12-item practice sets, and the bundled 3,000-word French dictionary operate **offline without sending data to AI servers**.

When you **explicitly initiate** one of the following actions, Texere sends only the minimum necessary text to an AI processing service to return a response:

| User Action | Data Sent | Purpose |
|---|---|---|
| **In-Context Deep Dive / Arbitrary Word Explanation** (for words/contexts not cached locally) | The selected French word/phrase and its surrounding sentence | Generate an English contextual explanation and grammar note |
| **Echo / Recall Writing Feedback** | Your typed French/English sentence or summary and the reference article context | Return concise learning feedback |
| **Personal Text Import** | The French text you explicitly paste or import | Segment paragraphs and extract study glosses/questions for your private library |

### Current & Planned Inference Providers
- **Current inference providers:** Requests may be processed by **DeepSeek** (`api.deepseek.com`) or **Alibaba Cloud Qwen / DashScope** (`dashscope.aliyuncs.com`) as a failover provider.
- **Planned architecture update:** Prior to paid public launch, requests will route through a Meowing Studio **Cloudflare Worker** security proxy solely for authentication, Apple App Attest verification, and rate limiting.
- **Important notice on imported text:** Please do not import confidential, sensitive, or personally identifiable information (such as private legal, medical, or financial documents) when using AI-assisted import or feedback features.

---

## 4. Curated Audio & Network Requests

- When curated Neural audio files are hosted on our CDN (**Cloudflare R2**), your device downloads `.m4a` audio segments for offline playback and caching. Standard HTTP request logs (such as IP address and requested audio file path) may be temporarily processed by Cloudflare to deliver content and prevent abuse.
- If hosted audio is unavailable, Texere falls back to Apple's on-device/system **AVSpeechSynthesizer**, which does not transmit data to Meowing Studio servers.

---

## 5. Payments & Subscriptions (When Enabled)

If you purchase a Pro subscription in a future release, payment processing is handled entirely by **Apple In-App Purchase (StoreKit)**. Meowing Studio does not collect, process, or store your credit card number or billing address. We receive only anonymous transaction receipts/entitlement status from Apple to unlock Pro features.

---

## 6. Children's Privacy

Texere is designed for adult learners (ages 16+) and is not directed at children under 13 (or the applicable minimum age in your jurisdiction). We do not knowingly collect personal information from children.

---

## 7. Your Rights & Data Deletion (GDPR / UK GDPR / CCPA / PIPEDA)

Depending on where you live, you have the right to access, correct, export, or delete your personal data:
- **On-device & iCloud data:** You can delete imported articles or saved words directly inside Texere, uninstall the app to remove local data, and manage or delete Texere's CloudKit container in **iOS/macOS Settings → Apple Account → iCloud**.
- **Inquiries:** For any privacy request or question, contact **Meowing Studio** at `privacy@texere.app`.

---

## 8. Changes to This Policy

We may update this Privacy Policy as Texere evolves (for example, when we add StoreKit subscriptions or update infrastructure providers). Any material changes will be reflected by updating the Effective Date above and within the app.
