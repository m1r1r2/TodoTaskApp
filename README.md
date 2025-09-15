GitHub Repository: https://github.com/m1r1r2/TodoTaskApp/


What you need before starting:

Your Computer Must Have:
Node.js (version 16 or newer) - Download here
Git - Download here
Code editor like VS Code - Download here
For iPhone Development:
Xcode from Mac App Store
CocoaPods - Install with: sudo gem install cocoapods
For Android Development:
Android Studio - Download here
Works on Windows, Mac, or Linux
Your Phone Must Have:
iPhone: Face ID or Touch ID enabled
Android: Fingerprint or face unlock setup
If you don't have these, you can use your phone's password/PIN
How to get the app running:
Step 1: Get the app code from GitHub
Open your computer's Terminal or Command Prompt and type:

# Download the app code
git clone https://github.com/m1r1r2/TodoTaskApp/
# Go into the app folder
cd SecureTodoApp
Step 2: Install everything the app needs
Still in Terminal/Command Prompt, type these one by one:

# Install all the app components
npm install

# Install special Expo modules
npx install-expo-modules@latest

# Install the security/authentication module
npx expo install expo-local-authentication
This might take 5-10 minutes to download everything

Step 3: Setup for your phone type
If you have an iPhone:
bash
# Go to iOS folder
cd ios

# Install iOS-specific components
pod install

# Go back to main folder
cd ..
Then open the file ios/TodoTaskApp/Info.plist and add this text:
<key>NSFaceIDUsageDescription</key>
<string>Use Face ID to unlock your TODOs</string>

Step 4: Start the app development server
In Terminal/Command Prompt:

# Start the app server (keep this running)
npx react-native start
