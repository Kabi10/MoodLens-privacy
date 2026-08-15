# MoodLens Privacy Policy

**Effective date:** August 14, 2026  
**Last updated:** August 14, 2026

**Canonical policy URL:** [https://kabi10.github.io/MoodLens-privacy/](https://kabi10.github.io/MoodLens-privacy/)

This Privacy Policy explains how the MoodLens Android application (“MoodLens,” “the app,” “we,” or “us”), package name `com.senthapps.moodlens`, handles information. MoodLens is maintained by the MoodLens project maintainer under the public GitHub account [Kabi10](https://github.com/Kabi10). Privacy and support inquiries can be sent to [kabilan321@gmail.com](mailto:kabilan321@gmail.com). No separate legal entity or postal address is represented by this policy.

## Summary

- Camera images are analyzed on the device. MoodLens does not upload camera frames or ML Kit face-analysis results to a cloud AI service.
- MoodLens saves mood-history records in the app's local Room database.
- MoodLens-managed cloud backup is off by default. Firebase/Drive uploads begin only after the user enables backup; Google Drive also requires the user to connect a Google account.
- Backup records do not contain camera image bytes or local image paths.
- MoodLens 2.0 opts out of Android Auto Backup and explicitly excludes app-private mood history from its Android cloud-backup and device-transfer rules.
- Google ML Kit may send limited SDK diagnostic and utilization metrics to Google; those metrics do not include camera images or face-analysis outputs.
- MoodLens does not sell personal data, show ads, or use data for advertising.

## Information MoodLens handles

### Camera frames and face cues

With camera permission, MoodLens uses the visible camera preview to detect a face and evaluate limited smile and eye-open probabilities with Google ML Kit Face Detection. Google Play services delivers the detector module at install time or first use; after delivery, inference runs on the device. The app uses these cues to produce conservative check-in labels such as “Happy,” “Neutral,” “Resting,” or “Face detected.”

Camera frames are processed transiently on the device. The MoodLens 2.0 check-in path does not save or upload those frames, create a face template, perform face recognition, or attempt to identify a person. ML Kit states that its API inputs and outputs remain on-device. MoodLens may separately back up the saved mood label and score metadata only through the user-enabled paths described below.

### Local mood history

MoodLens stores the following in its private local app database:

- a mood category and human-readable label;
- check-in date and time;
- limited confidence-derived scores;
- an internal record ID;
- a context note; and
- an optional local media reference field. MoodLens 2.0's ML Kit check-ins leave this field empty.

The app uses this information to display History, summaries, category counts, and recent check-ins.

### Optional Firebase backup and identifiers

MoodLens-managed cloud backup is off by default. If a user enables the cloud-backup switch in Settings, the app may schedule a background worker after startup and check-ins. When network, battery, and device-idle conditions are met, it may replace an authenticated Firebase snapshot with the current local mood history. Camera analysis and local History continue to work without enabling backup.

Turning cloud backup off cancels pending and future MoodLens backup work. It does not delete a Firebase or Google Drive copy uploaded while the setting was enabled.

The Firebase snapshot includes mood-history metadata, record timestamps and scores, and a Boolean indicating whether a local selfie reference exists. It excludes image bytes and the selfie URI/path itself. MoodLens organizes the snapshot under a stable per-install identifier derived from the device's Android ID or, when unavailable, a generated UUID. Firebase Authentication also creates an anonymous user ID; no name, email, or password is requested for this anonymous Firebase account.

Firebase and its SDKs may process IP addresses, user-agent/service metadata, Firebase app information, and authentication identifiers to operate, secure, maintain, and improve those services. MoodLens does not use those IP addresses to determine a user's location, request Android location permission, or read GPS location.

### Optional Google Drive backup

If cloud backup is enabled and a user chooses to connect a Google account, MoodLens requests Google Drive `drive.file` access. This scope allows the app to create and manage files it created or that the user opened with the app; it does not grant general access to every Drive file. MoodLens may process the connected account's email address locally for sign-in status and uploads the same mood-history JSON to an app-created `mood_history.json` file.

Google Drive backup is optional. Signing out or revoking Drive access stops future authorized Drive uploads, but it does not automatically delete an existing Drive file. Users can delete that file in Google Drive.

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

MoodLens may write local operational logs to diagnose failures and recover from camera, database, or background-work errors. The release candidate does not include Firebase Crashlytics or another remote crash-reporting SDK. Local logs become off-device data only if a user or device administrator independently exports them.

## How information is used

MoodLens uses information to:

- provide on-device face detection and check-in labels;
- save and display personal mood history;
- reconcile configured backups;
- authenticate and secure Firebase and optional Google Drive access;
- diagnose reliability and SDK performance; and
- prevent misuse of connected services.

MoodLens does not use mood history for advertising, credit, employment, insurance, eligibility, or automated decisions about a person.

## When information is disclosed

MoodLens does not sell personal information and does not provide personal information to advertising networks.

Information is processed by the following service providers only as needed for the features described above:

- **Google ML Kit** for the on-device detector and limited SDK metrics;
- **Google Firebase Authentication, Realtime Database, and Cloud Storage** for authenticated mood-history backup; and
- **Google Sign-In and Google Drive** when a user chooses Drive backup.

Google may use subprocessors and process data in countries where Google or its agents operate. Their handling is also governed by applicable Google terms and privacy notices:

- [Google Privacy Policy](https://policies.google.com/privacy)
- [Firebase Privacy and Security information](https://firebase.google.com/support/privacy)
- [ML Kit Terms and Privacy](https://developers.google.com/ml-kit/terms)
- [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)

Information may also be disclosed if required by law or necessary to protect users, the public, the app, or legal rights, subject to applicable law.

## Retention

- **Local history:** retained until an entry is deleted in History, app storage is cleared, or the app is uninstalled. MoodLens opts out of and explicitly excludes local data from Android backup/transfer rules for this release.
- **Firebase history:** created only after cloud backup is enabled and a constrained upload succeeds. It is maintained as a replace-in-place snapshot for the installation. Turning backup off, deleting local history, clearing app storage, or uninstalling does not itself delete a prior Firebase snapshot.
- **Google Drive history:** retained in the user's Drive until MoodLens replaces it or the user deletes the app-created file.
- **Service identifiers and metrics:** retained according to the applicable Google service's policies and controls.

We keep data only for the purposes described in this policy, subject to service-provider backup, security, and legal-retention requirements.

## User choices and deletion

Users can:

- deny or revoke Camera permission in Android Settings; History remains available, but no new camera check-ins can be created;
- leave cloud backup off and use on-device camera analysis and local History without MoodLens uploading mood records;
- turn cloud backup off to cancel pending and future MoodLens Firebase/Drive backup work;
- delete individual records from the MoodLens History screen;
- revoke MoodLens's Google account access and delete `mood_history.json` in Google Drive;
- clear MoodLens storage or uninstall the app to remove its current local data.

MoodLens does not offer a user-facing app account, MoodLens registration flow, or MoodLens profile. Firebase anonymous authentication is used only as a backend service identity after cloud backup is enabled. Optional Google Drive authorization connects an existing Google account for a user-selected Drive feature; it does not create a MoodLens app account.

The current app does not provide a verified command that deletes an already uploaded Firebase snapshot. Turning backup off, deleting a local entry, clearing app storage, or uninstalling must not be treated as remote deletion. Users can delete the app-created Google Drive file through Google Drive.

For privacy questions or requests, email [kabilan321@gmail.com](mailto:kabilan321@gmail.com). Do not send mood records, account tokens, device identifiers, or other unnecessary sensitive information. The public [MoodLens Privacy issues](https://github.com/Kabi10/MoodLens-privacy/issues) page may be used for non-sensitive policy questions only. These contact routes are not automatic remote-deletion mechanisms.

Depending on applicable law, users may have rights to access, correct, delete, object to processing, restrict processing, or obtain a portable copy of information. Contact the maintainer by email through the route above; requests will be evaluated and handled as required by applicable law. This does not represent an in-app deletion command or guarantee that a remote record can be identified from information available to the app user.

## Security

MoodLens uses the Android app sandbox for local data, HTTPS/TLS for active cloud and SDK traffic, scoped Google Drive authorization, Firebase authentication, and Firebase security rules. No system is perfectly secure, and we cannot guarantee absolute security.

## Camera permission

Camera permission is requested for the visible, user-facing check-in screen. If permission is denied, MoodLens shows an explanation and does not start camera analysis. MoodLens 2.0 does not request microphone, precise-location, device-admin, or accessibility permission for its active experience.

## Children

MoodLens is intended for adults, and the recommended Google Play target audience for the current release is Ages 18 and over only. The app is not directed to children or minors and has no minor-specific consent or parental-control flow. A parent or guardian who believes a child submitted data can contact us using the privacy-request process above.

## Wellness disclaimer

MoodLens is a self-reflection tool, not a medical device. It does not diagnose, treat, cure, or prevent any medical condition. Its labels are limited estimates based on visible smile and eye-open cues; they do not establish a person's emotional or mental-health state. Users should consult a qualified healthcare professional for medical advice, diagnosis, or treatment and contact local emergency services in an emergency.

## Changes to this policy

We may update this policy when the app, service providers, or legal requirements change. The effective or last-updated date at the top will be revised, and material changes will be described through the app, store listing, or policy site when appropriate.

## Contact

Policy maintainer: **MoodLens project maintainer (GitHub: Kabi10)**

Support and privacy email: [kabilan321@gmail.com](mailto:kabilan321@gmail.com)

Public non-sensitive policy issues: [https://github.com/Kabi10/MoodLens-privacy/issues](https://github.com/Kabi10/MoodLens-privacy/issues)

Published policy: [https://kabi10.github.io/MoodLens-privacy/](https://kabi10.github.io/MoodLens-privacy/)

Public developer profile: [https://github.com/Kabi10](https://github.com/Kabi10)

Do not include sensitive personal information in a public GitHub issue.
