---
layout: default
title: Privacy Policy
---


# Privacy Policy for Blocktomic

**Last updated: December 13, 2026**

This privacy policy explains how the Blocktomic app ("the App") handles your data.

## 1. Data stored on your device

The App is **offline-first**: your training data is stored on your device and is not uploaded to our servers. This includes:

- workout plans and activities;
- completed sessions and history;
- progress, streaks and badges;
- your profile (name, photo, weight, height, birth date);
- settings and preferences.

The only exceptions are the analytics described below (on by default; you can turn them off) and content you explicitly choose to share (Section 5).

## 2. GPS location

GPS is used **only during active workouts** to measure distance and speed. The distance covered is saved to your local workout history on your device. The raw GPS stream is **not stored**, and your location data is **never transmitted** to us or to any third party.

You can disable GPS at any time; the App also works with manual distance entry.

## 3. Product analytics (opt-out) and crash reporting (always on)

Keeping the App free and improving it requires anonymous statistics. For this we rely on our **legitimate interest** in understanding how the App is used and in keeping it stable and secure (GDPR Art. 6(1)(f)). We use:

- **PostHog** (PostHog Inc., EU Cloud) — product analytics: which screens you open, which workouts you start, complete, abandon or rate, which features you use (voice coach, GPS, backup, sharing) and onboarding steps.
- **Firebase Analytics** (Google) — standard app lifecycle events (first open, sessions) and a limited set of events used for aggregate product measurement, such as the first completed workout.
- **Firebase Crashlytics** (Google) — technical crash and error reports, used to diagnose and fix problems.

This data is **pseudonymous**, not fully anonymous: it is associated with a random device identifier generated on your device. It contains no name, email, profile photo, precise location or free-text content. The identifier cannot be used by us to identify you by name.

### Your choice

Product analytics is **on by default** and you can turn it off at any time in **Settings → Privacy**. When you turn it off, product analytics stops and session replay is disabled too. The only event still sent is the one recording your opt-out choice.

Crash reports are **not** controlled by that switch: they are processed on the basis of our legitimate interest in keeping the App stable and secure, are limited to technical diagnostic data (stack traces, device model, OS and app version, random device identifier) and never include your workout content, profile or free text. You can object to crash reporting at any time by writing to **blocktomic@gmail.com**; we will disable it for your device.

If we change analytics providers or materially expand the scope of the processing, we will inform you in the App and update this policy.

## 4. Session replay (optional, separate consent)

You can optionally allow **PostHog session replay**, which records how the App is used (taps, navigation and screen content) so we can identify friction and improve usability. This processing is based on your **consent**.

- Session replay is **off by default** and requires a **separate consent** in Settings → Privacy.
- Text and images are **masked** before capture. We do not intentionally record names, profile photos, free text or precise location.
- Replays are retained for a limited period (normally 30 days) and are used only for product improvement.
- You can disable session replay at any time; disabling analytics also disables session replay.

## 5. Cloud Firestore (remote content, feature feedback & shared workouts)

### Remote content catalog

To keep the built-in workout and activity catalog up to date, the App can read public content collections from Google Cloud Firestore. This is an **anonymous, read-only download of app content**: it happens without analytics being enabled (it is app content, not data collection), no personal data is involved, and if you are offline the App uses its built-in copy.

### Feature feedback

The App includes a feedback area where you can vote on upcoming features and submit ideas. These actions are **user-initiated** and are sent to Google Cloud Firestore (via Firebase) **only if product analytics is active** (on by default; you can turn it off in Settings → Privacy):

- feature votes (up/down), keyed by the anonymous device identifier;
- feature proposals (the text you write);
- custom activities you create (name, icon, category).

This data is pseudonymous and tied only to the random device identifier. With analytics turned off, none of this data is sent: feature voting and proposals are disabled in the App, and custom activities remain stored locally.

### Shared workouts

When you share a workout while online, the App publishes its structure to Google Cloud Firestore (collection `shared_workouts`) so it can be reached through a short link. Only the workout **structure** is uploaded (blocks, names, durations, distances, repetitions) — never profile data, history or GPS traces. The payload is stored anonymously, with no account and no link to you or your device identifier.

## 6. Advertising and payments

The App does **not** display advertising, does **not** use advertising identifiers and does **not** ask for donations or payments. Earlier versions could show opt-in rewarded ads; advertising and donations were removed in version 1.3.1.

## 7. Push notifications

The App can send optional push notifications about **new app versions** and **new workouts**. They are **on by default** and can be turned off at any time in **Settings → Notifications → App updates and new workouts**.

Push notifications are delivered through **Firebase Cloud Messaging** (Google). To deliver them, Firebase assigns the App a pseudonymous device token and the device subscribes to a language-specific topic (for example `updates_it`). We do **not** store the token or the topic subscription on our servers, and we do not link it to your identity. When you turn the switch off, the App unsubscribes from the topics and deletes the token; the device stops receiving these notifications. The operating system may still require you to allow notifications at system level.

## 8. Permissions

The App may request the following permissions, used only for the stated purpose:

- **Location**: to track distance during workouts with GPS;
- **Notifications**: to show the workout foreground notification, the optional inactivity reminder and the optional app/workout updates described in Section 7;
- **Camera**: optional, to add a photo to your profile (stored locally).

## 9. Third-party services

- **PostHog** (PostHog Inc.) — product analytics (opt-out) and optional session replay. EU Cloud. Privacy policy: <https://posthog.com/privacy>.
- **Firebase** (Google LLC) — Analytics (opt-out), Crashlytics (always on), Cloud Firestore and Cloud Messaging for push notifications. Privacy policy: <https://policies.google.com/privacy>.

We do not sell your personal data.

## 10. Data retention

- Product analytics events: normally up to 12 months.
- Session replays: normally up to 30 days.
- Crash reports: according to Firebase Crashlytics retention settings.
- Firestore feature votes/proposals and shared workouts: until removed or no longer needed.

We may retain aggregated or anonymised statistics for longer.

## 11. Your rights

Depending on your jurisdiction (including the GDPR and the Brazilian LGPD), you may have the right to:

- access the data we hold about you;
- request correction or deletion;
- restrict or object to processing;
- receive a portable copy of your data;
- withdraw consent at any time (without affecting the lawfulness of processing before withdrawal);
- lodge a complaint with your local data protection authority.

To exercise these rights, contact us at **blocktomic@gmail.com**. Because the App has no account, we may need your anonymous device identifier or other details to locate the relevant data.

## 12. International transfers

PostHog data is stored in the EU Cloud. Firebase/Google may process data outside your country, including in the United States, under appropriate safeguards such as Standard Contractual Clauses or the EU-US Data Privacy Framework. Firebase/Google processes data according to its own policy.

## 13. Changes to this policy

We may update this policy from time to time. The updated version will be published at this URL with a new “Last updated” date. If the changes are material, we will inform you in the App and update this policy.

## 14. Contact

**Data controller:** Blocktomic — contact: **blocktomic@gmail.com**.

If you have questions about this policy or your data, contact: **blocktomic@gmail.com**.

---

© 2026 Blocktomic. All rights reserved.
