# Setup Guide 🚀

## Prerequisites

Before setting up the ExpenseManager project, ensure you have the following installed on your development machine:

### System Requirements

- **Node.js**: Version 18 or higher (Recommended: Node.js 20+)
- **npm** or **yarn**: Package manager
- **Git**: Version control system
- **Watchman**: File watching service (macOS/Linux)

### Platform-Specific Requirements

#### iOS Development (macOS only)

- **Xcode**: Latest version from Mac App Store
- **iOS Simulator**: Included with Xcode
- **CocoaPods**: `sudo gem install cocoapods`

#### Android Development

- **Android Studio**: Latest version
- **Android SDK**: API Level 33 or higher
- **Java Development Kit (JDK)**: Version 17
- **Android Virtual Device (AVD)**: For emulation

## Project Setup

### 1. **Clone the Repository**

```bash
git clone https://github.com/mahesh2885858/ExpenseManager.git
cd ExpenseManager
```

### 2. **Install Dependencies**

```bash
# Using npm
npm install

# Using yarn
yarn install
```

### 3. **iOS Setup** (macOS only)

```bash
# Navigate to iOS directory and install pods
cd ios
pod install
cd ..
```

### 4. **Android Setup**

Ensure your Android development environment is properly configured:

1. **Set ANDROID_HOME environment variable**:

   ```bash
   # Add to ~/.bashrc or ~/.zshrc
   export ANDROID_HOME=$HOME/Android/Sdk
   export PATH=$PATH:$ANDROID_HOME/emulator
   export PATH=$PATH:$ANDROID_HOME/tools
   export PATH=$PATH:$ANDROID_HOME/tools/bin
   export PATH=$PATH:$ANDROID_HOME/platform-tools
   ```

2. **Reload your bash/zsh configuration**:
   ```bash
   source ~/.bashrc  # or ~/.zshrc
   ```

### 5. **Environment Configuration**

#### Metro Configuration

The project includes a pre-configured `metro.config.js`:

```javascript
const { getDefaultConfig, mergeConfig } = require("@react-native/metro-config");

const defaultConfig = getDefaultConfig(__dirname);

const config = {};

module.exports = mergeConfig(defaultConfig, config);
```

#### Babel Configuration

The `babel.config.js` is configured for React Native:

```javascript
module.exports = {
  presets: ["@react-native/babel-preset"],
};
```

## Running the Application

### 1. **Start the Metro Bundler**

```bash
# Start the development server
npm start
# or
yarn start
```

### 2. **Run on iOS** (macOS only)

```bash
# Run on iOS simulator
npm run ios
# or
yarn ios

# Run on specific iOS simulator
npx react-native run-ios --simulator="iPhone 15 Pro"

# Run on physical device
npx react-native run-ios --device="Your Device Name"
```

### 3. **Run on Android**

```bash
# Run on Android emulator/device
npm run android
# or
yarn android

# Run on specific device
npx react-native run-android --deviceId=YOUR_DEVICE_ID
```

### 4. **Available Scripts**

```json
{
  "scripts": {
    "android": "react-native run-android",
    "ios": "react-native run-ios",
    "lint": "eslint .",
    "start": "react-native start",
    "test": "jest"
  }
}
```

## Development Environment

### 1. **Code Quality Tools**

The project includes several tools for maintaining code quality:

#### ESLint Configuration

```javascript
// .eslintrc.js
module.exports = {
  root: true,
  extends: "@react-native",
};
```

#### Prettier Configuration

```javascript
// .prettierrc.js
module.exports = {
  arrowParens: "avoid",
  bracketSameLine: true,
  bracketSpacing: false,
  singleQuote: true,
  trailingComma: "all",
};
```

### 2. **TypeScript Configuration**

```json
// tsconfig.json
{
  "extends": "@react-native/typescript-config/tsconfig.json"
}
```

### 3. **Testing Setup**

```javascript
// jest.config.js
module.exports = {
  preset: "react-native",
};
```

Run tests:

```bash
npm test
# or
yarn test
```

## Project Structure Overview

```
ExpenseManager/
├── src/                     # Source code
│   ├── components/         # Reusable components
│   ├── screens/           # App screens
│   ├── navigation/        # Navigation setup
│   ├── stores/           # State management
│   ├── translations/     # Internationalization
│   ├── types/           # TypeScript definitions
│   └── common/          # Shared utilities
├── android/             # Android-specific code
├── ios/                # iOS-specific code
├── assets/             # Static assets
├── App.tsx             # Root component
├── theme.ts           # Theme configuration
└── package.json       # Dependencies
```

## Common Issues & Solutions

### 1. **Metro Bundler Issues**

**Problem**: Metro cache issues

```bash
# Clear Metro cache
npx react-native start --reset-cache
```

**Problem**: Port already in use

```bash
# Kill process on port 8081
lsof -ti:8081 | xargs kill -9

# Start with different port
npx react-native start --port 8082
```

### 2. **iOS Issues**

**Problem**: CocoaPods installation fails

```bash
# Update CocoaPods
sudo gem install cocoapods

# Clean and reinstall
cd ios
rm -rf Pods
rm Podfile.lock
pod install
```

**Problem**: Xcode build failures

```bash
# Clean Xcode build
cd ios
xcodebuild clean
```

### 3. **Android Issues**

**Problem**: Gradle daemon issues

```bash
# Clean and rebuild
cd android
./gradlew clean
cd ..
npx react-native run-android
```

**Problem**: SDK licenses not accepted

```bash
# Accept all SDK licenses
yes | $ANDROID_HOME/tools/bin/sdkmanager --licenses
```

### 4. **General Debugging**

**Problem**: Application crashes on startup

1. Check console logs in terminal
2. Use React Native Debugger or Flipper
3. Check device/simulator logs:
   - iOS: Xcode → Window → Devices and Simulators
   - Android: `adb logcat`

## Performance Optimization

### 1. **Development Build Optimization**

```bash
# Enable Hermes (already enabled in current setup)
# Check android/app/build.gradle and ios project settings
```

### 2. **Bundle Analysis**

```bash
# Analyze bundle size
npx react-native bundle \
  --platform android \
  --dev false \
  --entry-file index.js \
  --bundle-output ./bundle-output/android.bundle \
  --sourcemap-output ./bundle-output/android.map
```

### 3. **Memory Profiling**

Use Flipper or React Native Performance Monitor:

```bash
# Install Flipper and connect your device/emulator
```

## Production Build

### 1. **Android Release Build**

```bash
# Generate signed APK
cd android
./gradlew assembleRelease

# Generate signed Bundle
./gradlew bundleRelease
```

### 2. **iOS Release Build**

1. Open `ios/ExpenseManager.xcworkspace` in Xcode
2. Select "Any iOS Device" or your connected device
3. Product → Archive
4. Follow App Store Connect upload process

### 3. **Pre-release Checklist**

- [ ] Update version numbers in `package.json` and platform files
- [ ] Test on physical devices
- [ ] Verify all translations are working
- [ ] Check performance metrics
- [ ] Test offline functionality
- [ ] Verify theme switching works correctly
- [ ] Run all tests: `npm test`
- [ ] Check for console warnings/errors

## Deployment

### 1. **Android Deployment**

**Google Play Console**:

1. Create signed bundle: `./gradlew bundleRelease`
2. Upload to Play Console
3. Fill out store listing information
4. Submit for review

### 2. **iOS Deployment**

**App Store Connect**:

1. Archive in Xcode
2. Upload to App Store Connect
3. Configure app information
4. Submit for App Store review

### 3. **Code Signing**

**Android**:

- Use the provided keystore: `expense-manager.keystore`
- Update `android/gradle.properties` with signing config

**iOS**:

- Configure Xcode signing with your Apple Developer account
- Use automatic signing for development
- Use manual signing for production

## Next Steps

After successful setup:

1. **Familiarize with the codebase**: Review [Project Architecture](./Project-Architecture.md)
2. **Understand styling**: Check [Styling & Theming](./Styling-and-Theming.md)
3. **Learn about translations**: Read [Internationalization Guide](./Internationalization.md)
4. **Start development**: Begin with small changes and feature additions

## Getting Help

If you encounter issues:

1. Check this documentation
2. Review React Native troubleshooting guides
3. Check project issues on GitHub
4. Join React Native community forums
5. Consult the React Native documentation

Happy coding! 🚀
