# Setup Guide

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

## Running the Application

### 1. **Start the Metro Bundler**

```bash
# Start the development server
npm start
# or
yarn start
```

### 2. **Run on Android**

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

### 2. **Android Issues**

**Problem**: Gradle daemon issues

```bash
# Clean and rebuild
cd android
./gradlew clean
cd ..
npx react-native run-android
```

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

Happy coding!
