# MealConnect 🥫: Food Bank Client Registration App

An Android app that helps a community food program **register clients, manage volunteers, and record pickups with QR-code check-ins**. It replaces paper intake forms with a fast, role-based mobile workflow.

> Built by a team of students in CMPT 385 (Software Engineering) at Trinity Western University, over three Agile sprints.

<!-- TODO: add 3–4 screenshots (login, dashboard, registration form, QR scanner) to docs/screenshots/ and uncomment:
<p align="center">
  <img src="docs/screenshots/login.png" width="200" />
  <img src="docs/screenshots/dashboard.png" width="200" />
  <img src="docs/screenshots/register.png" width="200" />
  <img src="docs/screenshots/scanner.png" width="200" />
</p>
-->

## ✨ Features

- **Role-based access.** Admins and volunteers sign in with Firebase Authentication and see different dashboards. Roles are stored in Firestore.
- **Client registration and management.** Full CRUD for client records: household size, first language, eligibility (low income, newcomer, senior), dietary restrictions, and authorized pickup.
- **Unique client IDs.** A per-site ID generator gives every client a consistent, non-duplicate identifier.
- **QR-code check-ins.** The app generates a printable QR code for each client. Volunteers scan it with the camera (CameraX + ML Kit) to pull up the client and log the check-in with a timestamp, client ID and volunteer ID.
- **Pickup scheduling.** Checks whether today is a client's scheduled pickup day.
- **Reactive UI.** Room plus LiveData/ViewModel keep lists and detail screens in sync right after edits or deletes.

## 🏗️ Architecture

```
UI (Activities, ViewModels)  ──►  Repositories  ──►  Room (local SQLite cache)
                                        │
                                        └──────────►  Firebase Auth + Cloud Firestore
```

- **MVVM:** ViewModels expose LiveData to Activities, and Repositories hide where the data comes from.
- **Offline-first local store** with Room (`ClientDao`, `VolunteerDao`, `AdminDao`), synced to Firestore (`ClientSyncRepository`).

## 🧰 Tech stack

Java · Android SDK (min 31 / target 36) · Room · LiveData / ViewModel · Navigation · Firebase Auth · Cloud Firestore · CameraX · ML Kit Barcode Scanning · ZXing · Gradle

## 👤 My role (Eden Lakew)

- **Client registration flow:** built the intake screen (`ClientRegisterActivity`, `activity_client_register.xml`), including form handling and input validation for household, eligibility and dietary details.
- **Data models:** designed `Client` and `HouseholdMember`, the core models the rest of the app's storage and sync layers build on.
- **Login and branding:** redesigned the login screen and app naming and colors.

See [my commit](https://github.com/Eden-lakew/Client-Registration-application/commit/5f47521) (~950 lines across 11 files). The team's sprint history was squashed into one commit when the project moved from GitLab, so `main` doesn't show individual authorship.

## 🚀 Running it

1. Clone the repo and open it in **Android Studio** (Ladybug or newer).
2. Create your own Firebase project, enable **Email/Password Auth** and **Cloud Firestore**, and download your own `google-services.json` into `app/`. This file is not committed.
3. Build and run on an emulator or device with Android 12 or later.

## 📈 What I'd improve next

- Add unit tests for the repositories and the ID generator, and UI tests for the check-in flow
- Replace local SHA-256 password hashes with Firebase Auth everywhere
- Add Firestore security rules so each role only reads the data it needs
- Export check-in reports (CSV) for food-bank staff

## 📄 More docs

Sprint notes, coding conventions and the feature log are in [`docs/readme.txt`](docs/readme.txt).
