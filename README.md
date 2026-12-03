# Java Instagram Clone

An Android application built around a few Instagram-like actions: create an account, sign in, share an image, and read a feed of posts. Authentication, post data, and images are stored in Firebase.

## Features

- Registration and login
- Share an image post
- View your own posts
- View posts from other users, with the name of the person who shared them
- Store users, posts, and images in Firebase

## Technologies

- Java
- Android SDK
- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Picasso
- RecyclerView
- View Binding
- Material Components

The module compiles with Java 11.

## Requirements

- Android Studio
- JDK 11
- Android SDK
- A Firebase project with Authentication, Firestore, and Storage enabled

## Installation

```bash
git clone https://github.com/AliMukhtarli/JavaInstagramClone.git
cd JavaInstagramClone
```

Open the folder in Android Studio. The app expects Firebase configuration at `app/google-services.json`. Use the file downloaded from your own Firebase Android app, then sync Gradle.

## Usage

1. Register an account.
2. Sign in.
3. Open the feed.
4. Upload an image.
5. Confirm that the post appears with the account name.

## Project structure

```text
app/              Android application module
gradle/           Gradle wrapper
build.gradle
settings.gradle
```
