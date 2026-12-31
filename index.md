# MoodLens Privacy Policy

**Effective date:** August 14, 2026
**Last updated:** December 30, 2026

**Canonical policy URL:** [https://kabi10.github.io/MoodLens-privacy/](https://kabi10.github.io/MoodLens-privacy/)

This Privacy Policy explains how the MoodLens Android application (“MoodLens,” “the app,” “we,” or “us”), package name `com.senthapps.moodlens`, handles information. MoodLens is maintained by the MoodLens project maintainer under the public GitHub account [Kabi10](https://github.com/Kabi10). Privacy and support inquiries can be sent to [kabilan321@gmail.com](mailto:kabilan321@gmail.com). No separate legal entity or postal address is represented by this policy.

## Summary

- Camera images are analyzed on the device. MoodLens does not upload camera frames or face-analysis results.
- The camera only suggests a mood. Nothing is saved until the user chooses or confirms one.
- Saved moods stay in a private database on the user's phone. MoodLens has no server, account, or cloud backup, and the developer cannot see them.
- MoodLens 2.0 opts out of Android Auto Backup and explicitly excludes app-private mood history from its Android cloud-backup and device-transfer rules.
- Google ML Kit may send limited SDK diagnostic and utilization metrics to Google; those metrics do not include camera images or face-analysis outputs.
- MoodLens does not sell personal data, show ads, or use data for advertising.

## Information MoodLens handles

### Camera frames and face cues

With camera permission, MoodLens uses the visible camera preview to detect a face and evaluate limited smile and eye-open probabilities with Google ML Kit Face Detection. Google Play services delivers the detector module at install time or first use; after delivery, inference runs on the device. The app uses these cues only to suggest “Happy” or “Neutral.” The user can accept the suggestion or choose a different mood.

Camera frames are processed transiently on the device. The MoodLens 2.0 check-in path does not save or upload those frames, create a face template, perform face recognition, or attempt to identify a person. ML Kit states that its API inputs and outputs remain on-device.

### Local mood history

MoodLens stores the following in its private local app database:

- the mood the user chose or confirmed;
- check-in date and time;
- an internal record ID; and
- a short note saying whether the user confirmed or changed the camera's suggestion, and what it suggested. No image is saved.

The app uses this information to display History, summaries, category counts, and recent check-ins.

### ML Kit diagnostic metrics

Although face inputs and outputs stay on-device, Google states that ML Kit SDKs may collect limited diagnostic and utilization information. Depending on SDK behavior, this can include:

- device manufacturer/model, operating-system version, and available ML accelerators;
- app package/version information;
- a per-install identifier;
- API configuration such as image format/resolution and input/output sizes;
- feature initialization, detection, model/resource, and error events; and
- latency and other performance metrics.

Google uses this information for diagnostics, usage analytics, maintenance, improvement, and abuse prevention. MoodLens does not receive camera pixels or personal face results through those metrics. Google states that the listed ML Kit data is encrypted in transit and is not transferred by ML Kit to third parties.

### Android system backup and device transfer

MoodLens 2.0 sets `android:allowBackup="false"`. Its API 31+ extraction rules explicitly exclude every supported app-private domain from both cloud backup and device transfer, and its legacy full-backup rules exclude the same domains. Under the app's Android backup configuration, MoodLens files, the Room database, and preferences are excluded from Android Auto Backup and system device transfer. Users should not rely on Android system restore to preserve MoodLens History.

### Local technical logs

MoodLens may write local operational logs to diagnose failures and recover from camera or database errors. The release candidate does not include Firebase Crashlytics or another remote crash-reporting SDK. Local logs become off-device data only if a user or device administrator independently exports them.

## How information is used

MoodLens uses information to:

- provide on-device face detection and mood suggestions;
- save and display personal mood history;
- diagnose reliability and SDK performance.

MoodLens does not use mood history for advertising, credit, employment, insurance, eligibility, or automated decisions about a person.

## When information is disclosed

MoodLens does not sell personal information and does not provide personal information to advertising networks.

The only service provider involved is **Google ML Kit**, for the on-device detector and its limited SDK metrics. It does not receive mood history.

Google may use subprocessors and process data in countries where Google or its agents operate. Their handling is also governed by applicable Google terms and privacy notices:

- [Google Privacy Policy](https://policies.google.com/privacy)
- [ML Kit Terms and Privacy](https://developers.google.com/ml-kit/terms)
- [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)

Information may also be disclosed if required by law or necessary to protect users, the public, the app, or legal rights, subject to applicable law.

## Retention

- **Local history:** retained until an entry is deleted in History, app storage is cleared, or the app is uninstalled. MoodLens opts out of and explicitly excludes local data from Android backup/transfer rules for this release.
- **ML Kit identifiers and metrics:** retained according to the applicable Google service's policies and controls.

We keep data only for the purposes described in this policy, subject to service-provider backup, security, and legal-retention requirements.

## User choices and deletion

Users can:

- deny or revoke Camera permission in Android Settings; History remains available, but no new camera check-ins can be created;
- accept, change, or ignore the camera's suggestion;
- delete individual records from the MoodLens History screen;
- clear MoodLens storage or uninstall the app to remove its current local data.

MoodLens does not offer a user-facing app account, MoodLens registration flow, or MoodLens profile. Because saved moods exist only on the phone, deleting them there removes them. The developer holds no copy to return or delete.

For privacy questions or requests, email [kabilan321@gmail.com](mailto:kabilan321@gmail.com). Do not send mood records, account tokens, device identifiers, or other unnecessary sensitive information. The public [MoodLens Privacy issues](https://github.com/Kabi10/MoodLens-privacy/issues) page may be used for non-sensitive policy questions only.

Depending on applicable law, users may have rights to access, correct, delete, object to processing, restrict processing, or obtain a portable copy of information. Contact the maintainer by email through the route above; requests will be evaluated and handled as required by applicable law.

## Security

MoodLens uses the Android app sandbox for local data, and Google states that ML Kit diagnostic traffic is encrypted in transit. No system is perfectly secure, and we cannot guarantee absolute security.

## Camera permission

Camera permission is requested for the visible, user-facing check-in screen. If permission is denied, MoodLens shows an explanation and does not start camera analysis. MoodLens 2.0 does not request microphone, precise-location, device-admin, or accessibility permission for its active experience.

## Children

MoodLens is intended for adults, and the recommended Google Play target audience for the current release is Ages 18 and over only. The app is not directed to children or minors and has no minor-specific consent or parental-control flow. A parent or guardian who believes a child submitted data can contact us using the privacy-request process above.

## Wellness disclaimer

MoodLens is a self-reflection tool, not a medical device. It does not diagnose, treat, cure, or prevent any medical condition. Its suggestions are limited estimates based on visible smile and eye-open cues; they do not establish a person's emotional or mental-health state. Users should consult a qualified healthcare professional for medical advice, diagnosis, or treatment and contact local emergency services in an emergency.

## Changes to this policy

We may update this policy when the app, service providers, or legal requirements change. The effective or last-updated date at the top will be revised, and material changes will be described through the app, store listing, or policy site when appropriate.

## Contact

Policy maintainer: **MoodLens project maintainer (GitHub: Kabi10)**

Support and privacy email: [kabilan321@gmail.com](mailto:kabilan321@gmail.com)

Public non-sensitive policy issues: [https://github.com/Kabi10/MoodLens-privacy/issues](https://github.com/Kabi10/MoodLens-privacy/issues)

Published policy: [https://kabi10.github.io/MoodLens-privacy/](https://kabi10.github.io/MoodLens-privacy/)

Public developer profile: [https://github.com/Kabi10](https://github.com/Kabi10)

Do not include sensitive personal information in a public GitHub issue.
