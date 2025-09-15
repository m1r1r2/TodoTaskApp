# TodoTaskApp - Release Notes

**Repository:** [TodoTaskApp GitHub](https://github.com/m1r1r2/TodoTaskApp/)

## Version 1.0.0 - 2025-09-15

### Overview
Welcome to the initial release of **TodoTaskApp**! This app is a secure TODO list application built with React Native, featuring cross-platform support for iOS and Android.

### Key Features
- **Biometric Authentication**  
  Protect your TODOs using Face ID, Touch ID, or Android biometrics.

- **Full Task Management**  
  Add, update, and delete tasks easily.

- **Cross-Platform Support**  
  Works seamlessly on iOS and Android devices.

- **Easy Setup**  
  Step-by-step instructions for installing dependencies, configuring iOS (Info.plist & CocoaPods) and Android (Not required Permission), and running the app locally.

- **Security**  
  Ensures user’s TODO items are protected via device biometric authentication.

### Setup Requirements

**Your Computer Must Have:**
- Node.js (v16 or newer)  
- Git  
- Code editor like VS Code  

**For iPhone Development:**
- Xcode from Mac App Store  
- CocoaPods (`sudo gem install cocoapods`)  

**For Android Development:**
- Android Studio  
- Works on Windows, Mac, or Linux  

**Your Phone Must Have:**
- iPhone: Face ID or Touch ID enabled  
- Android: Fingerprint or face unlock setup  
- If unavailable, phone’s password/PIN can be used

### How to Get the App Running

**Step 1 : Clone the Repository **
```bash
git clone https://github.com/m1r1r2/TodoTaskApp/
cd TodoTaskApp

**Step 2: Install Dependencies**
npm install
npx install-expo-modules@latest
npx expo install expo-local-authentication

**Step 3: Setup for Your Device**
cd ios
pod install
cd ..

Add to ios/TodoTaskApp/Info.plist:

<key>NSFaceIDUsageDescription</key>
<string>Use Face ID to unlock your TODOs</string>

**Step 4: Start the App**
npx react-native start

**Testing Notes**

iOS: Requires Xcode + CocoaPods. Development build can run on your device using free Apple ID.

Android: Debug APK can be installed directly on the device; Android Studio recommended.

**Notes**

Initial release of TodoTaskApp.

Secure biometric authentication ensures user’s TODO items are protected.
