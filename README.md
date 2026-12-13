<div align="center">

<img src="Assets/Logo.jpg" alt="Collabnest Logo" width="180">

# Collabnest

### Connect. Collaborate. Learn.

A student-centric social media platform designed to bridge the communication gap between students and teachers.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Status](https://img.shields.io/badge/Status-In%20Development-22C55E?style=for-the-badge)

</div>

---

## 📖 About the Project

**Collabnest** is an educational social networking application built with Flutter and Firebase that aims to bring students and teachers together in a shared digital community.

The idea behind Collabnest is to make academic communication more accessible, interactive, and engaging. Students should be able to connect directly with their teachers, ask questions, share their achievements, discover educational resources, and collaborate with their peers beyond the classroom.

Originally developed as an academic lab project, Collabnest explores how social media can be used to create a more connected learning environment.

## 🎯 Project Objectives

- Bridge the communication gap between students and teachers.
- Encourage collaborative learning and knowledge sharing.
- Create a dedicated social platform for academic communities.
- Make educational resources and announcements easily accessible.
- Help students showcase their skills, projects, and achievements.

## ✨ Features

### 🔐 Authentication
- Email and password registration.
- User login using Firebase Authentication.
- Form validation and authentication error handling.

### 🏠 Social Feed
- Social media-inspired home feed.
- Sample posts with images and captions.
- User avatars and post timestamps.

### 👤 Student Profile
- Personal and academic information display.
- Profile picture selection from the device gallery.
- Dedicated profile interface.

### 📰 Academic News
- Dedicated section for academic news and announcements.
- Interface prepared for future news integration.

### 📚 Tutorials
- Dedicated section for educational tutorials and guides.
- Foundation for a centralized learning resource library.

### 📱 User Interface
- Material Design components.
- Bottom navigation for easy access.
- Organized layouts and intuitive navigation.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Programming language |
| Firebase Core | Firebase initialization |
| Firebase Authentication | User registration and login |
| Cloud Firestore | Database integration dependency |
| Firebase Storage | Cloud storage dependency |
| Image Picker | Image selection from device gallery |
| Material Design | User interface components |

## 📂 Project Structure

```text
Collabnest/
├── android/                  # Android-specific configuration
├── Assets/                   # Images, logos and other assets
├── lib/
│   ├── app/
│   │   └── user_auth/
│   │       └── firebase_auth_implementation/
│   │           └── firebase_auth_service.dart
│   └── main.dart             # Application entry point and UI
├── test/                     # Test files
├── web/                      # Web-specific configuration
├── pubspec.yaml              # Dependencies and asset configuration
├── pubspec.lock
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed and configured.

- [Flutter SDK](https://flutter.dev/)
- Dart SDK compatible with `^3.6.1`
- [Android Studio](https://developer.android.com/studio) or [VS Code](https://code.visualstudio.com/)
- [Firebase](https://firebase.google.com/) account
- Android emulator or physical Android device

### 1. Clone the Repository

```bash
git clone https://github.com/AfnanRafin/Collabnest.git
```

### 2. Navigate to the Project

```bash
cd Collabnest
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Configure Firebase

To use your own Firebase backend:

- Create a project in the [Firebase Console](https://console.firebase.google.com/).
- Register your Android application.
- Enable Email/Password authentication.
- Download `google-services.json` and place it inside `android/app/`.
- Update the Firebase configuration in `lib/main.dart` with your project's credentials.

### 5. Run the Application

```bash
flutter run
```

## 🗺️ Development Roadmap

| Feature | Status |
|---|---|
| User Registration | ✅ Implemented |
| User Login | ✅ Implemented |
| Bottom Navigation | ✅ Implemented |
| Social Feed with Sample Posts | ✅ Implemented |
| Profile Interface | ✅ Implemented |
| Profile Image Selection | ✅ Implemented |
| Academic News | 🚧 UI Prototype |
| Educational Tutorials | 🚧 UI Prototype |
| Student and Teacher Accounts | 📋 Planned |
| Direct Student–Teacher Messaging | 📋 Planned |
| Real-Time Social Feed | 📋 Planned |
| Post Creation and Sharing | 📋 Planned |
| Likes and Comments | 📋 Planned |
| Study Groups | 📋 Planned |
| Assignment and Resource Sharing | 📋 Planned |
| Push Notifications | 📋 Planned |
| Dark Mode | 📋 Planned |

## 💡 Future Vision

The long-term vision for Collabnest is to create a complete educational social network where:

- **Students** can ask questions, share projects, and collaborate with classmates.
- **Teachers** can communicate directly with students, publish announcements, and share learning materials.
- **Academic communities** can organize discussions, exchange knowledge, and build meaningful connections.

Collabnest aims to make learning a more social and collaborative experience, both inside and outside the classroom.

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome!

1. Fork the repository.
2. Create a new feature branch.

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes.

   ```bash
   git commit -m "Add your feature"
   ```

4. Push to your branch.

   ```bash
   git push origin feature/your-feature
   ```

5. Open a pull request.

## 👨‍💻 Author

**Afnan Rafin**

Developed as an academic lab project using Flutter and Firebase.

[![GitHub](https://img.shields.io/badge/GitHub-AfnanRafin-181717?style=for-the-badge&logo=github)](https://github.com/AfnanRafin)

---

<div align="center">

### ⭐ Support the Project

If you find Collabnest interesting, consider giving the repository a star!

**Built with ❤️ by [Afnan Rafin](https://github.com/AfnanRafin)**

*Connecting students and teachers beyond the classroom.*

</div>
