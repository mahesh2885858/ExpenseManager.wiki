# ExpenseManager Documentation 📚

Welcome to the comprehensive documentation for **ExpenseManager** - a modern, cross-platform expense tracking mobile application built with React Native.

## 📖 Documentation Overview

This wiki provides detailed guidance on all aspects of the ExpenseManager project, from initial setup to advanced development patterns. Whether you're a new contributor or an experienced developer, these guides will help you understand and work effectively with the codebase.

## 🚀 Getting Started

### Quick Navigation

| Section                                               | Description                                               | Best For                       |
| ----------------------------------------------------- | --------------------------------------------------------- | ------------------------------ |
| **[Project Overview](./Project-Overview.md)**         | High-level project introduction, features, and tech stack | New team members, stakeholders |
| **[Setup Guide](./Setup-Guide.md)**                   | Complete installation and development environment setup   | Developers setting up locally  |
| **[Project Architecture](./Project-Architecture.md)** | Detailed codebase structure and architectural decisions   | Developers, code reviewers     |

## 🎨 Development Guides

### Core Development

| Section                                               | Description                                          | Best For                           |
| ----------------------------------------------------- | ---------------------------------------------------- | ---------------------------------- |
| **[Component Guidelines](./Component-Guidelines.md)** | Component architecture, patterns, and best practices | Frontend developers                |
| **[Styling & Theming](./Styling-and-Theming.md)**     | Theming system, design tokens, and styling patterns  | UI/UX developers, designers        |
| **[State Management](./State-Management.md)**         | Zustand stores, patterns, and data flow              | Developers working with app state  |
| **[Internationalization](./Internationalization.md)** | Translation system and multi-language support        | Developers adding language support |

## 🏗️ Architecture Highlights

ExpenseManager is built with modern React Native practices and tools:

- **🎯 TypeScript**: Full type safety across the codebase
- **🏪 Zustand**: Lightweight, powerful state management
- **🎨 Material Design 3**: Modern, adaptive UI design system
- **🌍 i18next**: Comprehensive internationalization support
- **📱 Cross-Platform**: iOS and Android with shared codebase
- **⚡ Performance**: MMKV for fast local storage, optimized navigation

## 📁 Project Structure Quick Reference

```
ExpenseManager/
├── src/
│   ├── components/       # Atomic design components
│   │   ├── atoms/       # Basic UI building blocks
│   │   ├── molecules/   # Simple component combinations
│   │   └── organisms/   # Complex UI sections
│   ├── screens/         # Application screens
│   ├── navigation/      # Navigation configuration
│   ├── stores/         # Zustand state management
│   ├── translations/   # i18next language files
│   ├── types/          # TypeScript definitions
│   └── common/         # Shared utilities
├── android/            # Android platform code
├── ios/               # iOS platform code
└── assets/            # Static assets
```

## 🛠️ Development Workflow

### 1. **First Time Setup**

1. Follow the [Setup Guide](./Setup-Guide.md) for environment configuration
2. Review [Project Architecture](./Project-Architecture.md) to understand the codebase
3. Check [Component Guidelines](./Component-Guidelines.md) for development patterns

### 2. **Feature Development**

1. Understand the [State Management](./State-Management.md) patterns
2. Follow [Styling & Theming](./Styling-and-Theming.md) guidelines for UI consistency
3. Add translations using the [Internationalization](./Internationalization.md) guide

### 3. **Code Quality**

- Use TypeScript for all new code
- Follow the established component patterns
- Test components and state logic
- Maintain theme consistency
- Add appropriate translations

## 🎯 Key Features

### Current Implementation

- ✅ **Account Management**: Multiple account support with balances
- ✅ **Initial Setup Flow**: Guided user onboarding
- ✅ **Theme System**: Automatic light/dark mode switching
- ✅ **State Persistence**: Local data storage with MMKV
- ✅ **Navigation**: Stack and tab navigation setup
- ✅ **Translation Framework**: i18next integration ready

### Architecture Ready For

- 🔄 **Transaction Management**: Add, edit, delete transactions
- 📊 **Analytics & Reports**: Expense insights and visualizations
- 📸 **Receipt Capture**: Camera integration for receipt scanning
- 🔄 **Data Sync**: Cloud synchronization capabilities
- 📱 **Enhanced UI**: Additional screens and interactions

## 🤝 Contributing

When contributing to ExpenseManager:

1. **Read the Docs**: Familiarize yourself with the relevant documentation sections
2. **Follow Patterns**: Use established patterns and conventions
3. **Type Safety**: Maintain TypeScript coverage
4. **Component Structure**: Follow atomic design principles
5. **Testing**: Add tests for new functionality
6. **Translations**: Add translation keys for user-facing text

## 📞 Support & Resources

### Development Resources

- **React Native Docs**: [reactnative.dev](https://reactnative.dev)
- **React Navigation**: [reactnavigation.org](https://reactnavigation.org)
- **React Native Paper**: [callstack.github.io/react-native-paper](https://callstack.github.io/react-native-paper)
- **Zustand**: [github.com/pmndrs/zustand](https://github.com/pmndrs/zustand)
- **i18next**: [i18next.com](https://www.i18next.com)

### Quick Links

- 🔧 **Setup Issues**: Check [Setup Guide](./Setup-Guide.md) troubleshooting
- 🎨 **Styling Questions**: Review [Styling & Theming](./Styling-and-Theming.md)
- 🏗️ **Architecture Decisions**: See [Project Architecture](./Project-Architecture.md)
- 🌍 **Translation Help**: Follow [Internationalization](./Internationalization.md)

---

**Happy coding!** 🚀 This documentation is designed to help you be productive quickly while maintaining code quality and consistency across the ExpenseManager project.
