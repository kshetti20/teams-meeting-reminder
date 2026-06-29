# Teams Meeting Reminder

## Project Overview

Teams Meeting Reminder is a native Android application built with Kotlin and Jetpack Compose.

The application authenticates users with their Microsoft account using the Microsoft Authentication Library (MSAL), retrieves Microsoft Teams meetings from Microsoft Graph API, stores them locally, and schedules reliable reminders before meetings.

The goal of this project is to build a production-quality Android application while following modern Android development best practices and Clean Architecture principles.

---

# Objectives

* Authenticate users securely using Microsoft Authentication Library (MSAL).
* Retrieve Microsoft Teams meetings from Microsoft Graph API.
* Cache meeting data locally using Room.
* Display meetings using a modern Jetpack Compose UI.
* Schedule reliable reminders using AlarmManager.
* Keep meetings synchronized using WorkManager.
* Support offline access.
* Follow Clean Architecture and MVVM.

---

# Technology Stack

| Category              | Technology                              |
| --------------------- | --------------------------------------- |
| Language              | Kotlin                                  |
| UI                    | Jetpack Compose + Material 3            |
| Architecture          | Clean Architecture + MVVM               |
| Dependency Injection  | Hilt                                    |
| Networking            | Retrofit + OkHttp                       |
| Authentication        | Microsoft Authentication Library (MSAL) |
| API                   | Microsoft Graph API                     |
| Database              | Room                                    |
| Background Processing | WorkManager                             |
| Notifications         | AlarmManager + NotificationManager      |
| Async                 | Kotlin Coroutines + Flow                |

---

# High-Level Architecture

```
Presentation
│
├── Compose UI
├── ViewModels
│
Domain
│
├── Models
├── Repository Interfaces
└── Use Cases
│
Data
│
├── Remote (Microsoft Graph API)
├── Local (Room Database)
└── Repository Implementations
│
Android System
│
├── AlarmManager
├── WorkManager
└── NotificationManager
```

---

# Application Flow

```
User
   │
   ▼
Microsoft Login (MSAL)
   │
   ▼
Access Token
   │
   ▼
Microsoft Graph API
   │
   ▼
Repository
   │
   ├── Room Database
   └── UI
   │
   ▼
Alarm Scheduler
   │
   ▼
Notification
```

---

# Project Structure

```
app
│
├── auth
├── data
│   ├── local
│   ├── remote
│   └── repository
│
├── domain
│   ├── model
│   ├── repository
│   └── usecase
│
├── di
│
├── ui
│   ├── components
│   ├── feature
│   └── theme
│
├── alarm
├── notification
├── receiver
├── worker
└── utils
```

---

# Engineering Principles

* Follow SOLID principles.
* Follow Clean Architecture.
* Keep UI and business logic separated.
* Use Repository Pattern.
* Keep ViewModels lightweight.
* Prefer Kotlin Coroutines and Flow.
* Avoid deprecated Android APIs.
* Keep classes focused on a single responsibility.
* Ensure the project builds after every completed feature.

---

# Quality Goals

* Offline-first experience
* Material 3 design
* Dark mode support
* Fast startup
* Battery-efficient background work
* Secure authentication
* Accessible UI
* Production-quality code

---

# Development Milestones

1. Project foundation
2. Authentication with MSAL
3. Microsoft Graph integration
4. Local persistence with Room
5. Meeting list UI
6. Alarm scheduling
7. Notifications
8. Background synchronization
9. Testing
10. Production release
