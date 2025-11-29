# Notes App 📝

A comprehensive, cross-platform Notes application built with Flutter. Create, organize, and manage your notes with ease across web, Android, and iOS platforms.

![Notes App](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

## ✨ Features

- 📝 **Create & Edit Notes**: Rich text editing with title and content
- 🔍 **Search Functionality**: Quickly find notes by title or content
- 📂 **Categories**: Organize notes into categories (Work, Personal, Ideas, Todo, General)
- 📌 **Pin Important Notes**: Keep important notes at the top
- 🌙 **Dark Mode Support**: Automatic theme switching
- 💾 **Local Storage**: All notes are stored locally using SharedPreferences
- 📱 **Cross-Platform**: Works on Web, Android, and iOS
- 🎨 **Material 3 Design**: Modern and beautiful UI

## 🚀 Live Demo

🌐 **Web Version**: [https://yourusername.github.io/practical10/](https://yourusername.github.io/practical10/)

📱 **Android APK**: Download from [Releases](https://github.com/yourusername/practical10/releases)

## 🛠️ Installation

### For Users

#### Web Version

Simply visit the [web app](https://yourusername.github.io/practical10/) in your browser.

#### Android

1. Download the latest APK from [Releases](https://github.com/yourusername/practical10/releases)
2. Enable "Unknown sources" in your Android settings
3. Install the APK file

### For Developers

#### Prerequisites

- Flutter SDK (3.24.0 or later)
- Dart SDK
- Android Studio / VS Code
- Git

#### Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/practical10.git
   cd practical10
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Run the app**

   ```bash
   # For web
   flutter run -d chrome

   # For Android
   flutter run

   # For iOS
   flutter run -d ios
   ```

## 📦 Build Instructions

### Web Build

```bash
flutter build web --release
```

### Android APK

```bash
flutter build apk --release
```

### Android App Bundle

```bash
flutter build appbundle --release
```

### iOS Build

```bash
flutter build ios --release
```

## 🔧 Development

### Project Structure

```
lib/
├── main.dart           # Main app entry point and all app logic
test/
├── widget_test.dart    # Widget tests
web/
├── index.html          # Web entry point
├── manifest.json       # PWA manifest
.github/
└── workflows/
    └── deploy.yml      # GitHub Actions for CI/CD
```

### Key Dependencies

- `flutter`: SDK
- `shared_preferences`: Local data storage
- `cupertino_icons`: iOS-style icons

### Testing

```bash
flutter test
```

### Code Analysis

```bash
flutter analyze
```

## 🚀 Deployment

### GitHub Pages (Web)

1. Fork this repository
2. Enable GitHub Actions in repository settings
3. Enable GitHub Pages in repository settings
4. Push to `main` branch
5. The app will be automatically deployed to GitHub Pages

### Google Play Store (Android)

1. Build the app bundle: `flutter build appbundle --release`
2. Upload the `.aab` file to Google Play Console
3. Follow Google Play Store guidelines for publishing

### Apple App Store (iOS)

1. Build for iOS: `flutter build ios --release`
2. Open `ios/Runner.xcworkspace` in Xcode
3. Archive and submit to App Store Connect

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Commit your changes
   ```bash
   git commit -m 'Add amazing feature'
   ```
4. Push to the branch
   ```bash
   git push origin feature/amazing-feature
   ```
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- Material Design for the UI guidelines
- The open-source community for inspiration and support

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/yourusername/practical10/issues) page
2. Create a new issue if your problem isn't already reported
3. Provide as much detail as possible in your issue report

## 🔮 Future Enhancements

- [ ] Cloud synchronization
- [ ] Note sharing functionality
- [ ] Rich text formatting
- [ ] File attachments
- [ ] Export/Import functionality
- [ ] Voice notes
- [ ] Reminders and notifications
- [ ] Collaborative editing

---

Made with ❤️ using Flutter
