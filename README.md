# Wejha — Public Transportation Ridership Optimization

Wejha is a Flutter application project focused on public transportation services. Its codebase includes separate user, driver, and administrator experiences, backed by Firebase services.

## Project Overview

The application brings together passenger-facing transport features and operational tools for managing routes, stations, buses, bookings, and driver requests. The repository also includes architecture and data-flow documentation.

## Features represented in the codebase

- User account registration, login, and profile management
- Browse transport locations and stations
- Map-based station discovery
- Booking and booking-history screens
- Driver dashboard and request-management screens
- Administrative screens for buses, stations, accounts, and bookings
- Firebase Authentication, Cloud Firestore, Cloud Functions, and Firebase Storage integration

## Technology Stack

- **Application:** Flutter / Dart
- **Backend services:** Firebase Authentication, Cloud Firestore, Cloud Functions, Firebase Storage
- **Maps:** Google Maps Flutter
- **Platforms configured:** Android, iOS, and Web

## Repository Documentation

The repository includes supporting design artifacts:

- `Artichacture Design.png` — architecture design
- `DFD 0.png` and `DFD 1.png` — data-flow diagrams
- `ERD.png` — entity-relationship diagram

## Getting Started

### Prerequisites

- Flutter SDK compatible with the Dart SDK constraint in `pubspec.yaml`
- Android Studio and/or Xcode for mobile builds
- A configured Firebase project
- Platform-specific Google Maps configuration, where required

### Run locally

1. Clone this repository.
2. Review the Firebase configuration for your own Firebase project. Do not publish private credentials or service-account keys.
3. From the project root, run:

   ```bash
   flutter pub get
   flutter run
   ```

4. Select an available configured device or browser target.

The app depends on Firebase and platform-specific configuration, so a fresh clone may require setup before it can run.

## Important Security Note

The checked-in Firestore rules currently allow unauthenticated reads and creates for several collections. These rules are not suitable for production. Review and tighten Firestore and Storage rules, validate all access on the server, and rotate any credentials that may have been exposed. Configure Firebase using your own project settings before deployment.

## Project Status

This repository documents the implementation and architecture of the Wejha project. Verify the current Firebase setup and build configuration before using it as a deployable application.
