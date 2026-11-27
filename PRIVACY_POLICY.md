---
layout: default
title: Privacy Policy
---


# Privacy Policy for Blocktomic

**Last updated: November 27, 2026**

This privacy policy explains how the Blocktomic app ("the App") handles your data.

## 1. Data stored on your device

The App is **offline-first**: your training data is stored on your device and is not uploaded to our servers. This includes:

- workout plans and activities;
- completed sessions and history;
- progress, streaks and badges;
- your profile (name, photo, weight, height, birth date);
- settings and preferences.

The only exceptions are the optional analytics described below and content you explicitly choose to share (Section 5).

## 2. GPS location

GPS is used **only during active workouts** to measure distance and speed. The distance covered is saved to your local workout history on your device. The raw GPS stream is **not stored**, and your location data is **never transmitted** to us or to any third party.

You can disable GPS at any time; the App also works with manual distance entry.

## 3. Product analytics and crash reporting (optional, with consent)

Keeping the App free and improving it requires anonymous statistics. If you explicitly consent, we use:

- **PostHog** (PostHog Inc., EU Cloud) — product analytics: which screens you open, which workouts you start, complete, abandon or rate, which features you use (voice coach, GPS, backup, sharing), onboarding steps and consent choices.
- **Firebase Analytics** (Google) — a limited set of events needed to measure advertising campaigns, such as the first completed workout.
- **Firebase Crashlytics** (Google) — technical crash and error reports to fix bugs.

This data is **pseudonymous**, not fully anonymous: it is associated with a random device identifier generated on your device. It contains no name, email, profile photo, precise location or free-text content. The identifier cannot be used by us to identify you by name.

### Your consent

Nothing is collected until you explicitly consent. On first launch the App asks for your permission; you can change your choice at any time in **Settings → Privacy**. If you decline or later revoke consent, product analytics and crash reporting are disabled.

If we change analytics providers or expand the scope of the processing, we may ask you to confirm your consent again.

## 4. Session replay (optional, separate consent)

You can optionally allow **PostHog session replay**, which records how the App is used (taps, navigation and screen content) so we can identify friction and improve usability.

- Session replay is **off by default** and requires a **separate consent** in Settings → Privacy.
- Text and images are **masked** before capture. We do not intentionally record names, profile photos, free text or precise location.
- Replays are retained for a limited period (normally 30 days) and are used only for product improvement.
- You can disable session replay at any time; disabling analytics also disables session replay.

## 5. Cloud Firestore (remote content, feature feedback & shared workouts)

### Remote content catalog

To keep the built-in workout and activity catalog up to date, the App can read public content collections from Google Cloud Firestore. This is an **anonymous, read-only download of app content**: it happens without analytics consent (it is app content, not data collection), no personal data is involved, and if you are offline the App uses its built-in copy.

### Feature feedback

The App includes a feedback area where you can vote on upcoming features and submit ideas. These actions are **user-initiated** and are sent to Google Cloud Firestore (via Firebase) **only if you have given analytics consent**:

- feature votes (up/down), keyed by the anonymous device identifier;
- feature proposals (the text you write);
- custom activities you create (name, icon, category).

This data is pseudonymous and tied only to the random device identifier. Without consent, none of this data is sent: feature voting and proposals are disabled in the App, and custom activities remain stored locally.

### Shared workouts

When you share a workout while online, the App publishes its structure to Google Cloud Firestore (collection `shared_workouts`) so it can be reached through a short link. Only the workout **structure** is uploaded (blocks, names, durations, distances, repetitions) — never profile data, history or GPS traces. The payload is stored anonymously, with no account and no link to you or your device identifier.

## 6. Advertising

The App may display rewarded video advertisements provided by Google AdMob. Watching an ad is **always opt-in**: it happens only when you explicitly tap the corresponding button in the App (Support section), in exchange for the Supporter badge. Advertisements are served by Google and are subject to Google's privacy policies.

## 7. Permissions

The App may request the following permissions, used only for the stated purpose:

- **Location**: to track distance during workouts with GPS;
- **Notifications**: to show the workout foreground notification and the optional weekly support reminder (local only);
- **Camera**: optional, to add a photo to your profile (stored locally).

## 8. Third-party services

- **PostHog** (PostHog Inc.) — product analytics and optional session replay. EU Cloud. Privacy policy: <https://posthog.com/privacy>.
- **Firebase** (Google LLC) — limited Analytics for advertising measurement, Crashlytics and Cloud Firestore. Privacy policy: <https://policies.google.com/privacy>.
- **Google AdMob** (Google LLC) — rewarded advertisements. Privacy policy: <https://policies.google.com/privacy>.
- **PayPal** — donations (Supporter feature). Privacy policy: <https://www.paypal.com/privacy>.

We do not sell your personal data.

## 9. Data retention

- Product analytics events: normally up to 12 months.
- Session replays: normally up to 30 days.
- Crash reports: according to Firebase Crashlytics retention settings.
- Firestore feature votes/proposals and shared workouts: until removed or no longer needed.

We may retain aggregated or anonymised statistics for longer.

## 10. Your rights

Depending on your jurisdiction (including the GDPR and the Brazilian LGPD), you may have the right to:

- access the data we hold about you;
- request correction or deletion;
- restrict or object to processing;
- receive a portable copy of your data;
- withdraw consent at any time (without affecting the lawfulness of processing before withdrawal);
- lodge a complaint with your local data protection authority.

To exercise these rights, contact us at **blocktomic@gmail.com**. Because the App has no account, we may need your anonymous device identifier or other details to locate the relevant data.

## 11. International transfers

PostHog data is stored in the EU Cloud. Firebase/Google may process data outside your country, including in the United States, under appropriate safeguards such as Standard Contractual Clauses or the EU-US Data Privacy Framework. AdMob and PayPal process data according to their own policies.

## 12. Changes to this policy

We may update this policy from time to time. The updated version will be published at this URL with a new “Last updated” date. If the changes are material, we may ask for your consent again inside the App.

## 13. Contact

If you have questions about this policy or your data, contact: **blocktomic@gmail.com**.

---

© 2026 Blocktomic. All rights reserved.
