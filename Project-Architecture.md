# Project Architecture 🏗️

## Overview

ExpenseManager follows a modular, feature-based architecture designed for scalability, maintainability, and developer experience. The project structure is organized into logical layers and follows React Native best practices.

## Directory Structure

```
ExpenseManager/
├── src/                          # Source code root
│   ├── components/               # Reusable UI components
│   │   ├── atoms/               # Basic building blocks
│   │   ├── molecules/           # Simple component combinations
│   │   ├── organisms/           # Complex components
│   │   └── index.ts             # Component exports
│   ├── navigation/              # Navigation configuration
│   │   ├── MainStack.tsx        # Root stack navigator
│   │   └── MainBottomTabs.tsx   # Bottom tab navigator
│   ├── screens/                 # Application screens
│   │   ├── AddTransaction/      # Add transaction screen
│   │   ├── HomeScreen/          # Home dashboard
│   │   ├── InitialSetup/        # Onboarding screens
│   │   └── Transactions/        # Transaction list screen
│   ├── stores/                  # Zustand state stores
│   │   ├── accountsStore.ts     # Account management state
│   │   └── transactionsStore.ts # Transaction state
│   ├── translations/            # Internationalization
│   │   ├── i18n.ts             # i18next configuration
│   │   ├── index.ts            # Resource exports
│   │   └── lang/               # Language files
│   ├── types/                   # TypeScript definitions
│   │   ├── accounts.d.ts       # Account types
│   │   ├── categories.d.ts     # Category types
│   │   ├── navigation.d.ts     # Navigation types
│   │   ├── transactions.d.ts   # Transaction types
│   │   └── index.d.ts          # Type exports
│   ├── hooks/                   # Custom React hooks
│   ├── common/                  # Shared utilities
│   │   ├── constants.ts        # App constants
│   │   ├── styles.ts           # Global styles
│   │   └── index.ts            # Common exports
│   ├── Main.tsx                 # App entry point
│   └── storage.ts               # MMKV storage configuration
├── assets/                      # Static assets
├── android/                     # Android-specific files
├── ios/                         # iOS-specific files
├── App.tsx                      # Root App component
├── theme.ts                     # Theme configuration
├── theme_one.json              # Material Design theme
└── package.json                # Dependencies and scripts
```

## Architectural Patterns

### 1. Component Architecture (Atomic Design)

The component structure follows atomic design principles:

#### **Atoms** (`src/components/atoms/`)

- Basic building blocks that can't be broken down further
- Example: `PressableWithFeedback` - Enhanced pressable with visual feedback

```tsx
// PressableWithFeedback.tsx
const PressableWithFeedback = (props: PressableProps) => {
  return (
    <Pressable
      {...props}
      style={({ pressed }) => [
        { opacity: pressed ? 0.6 : props.disabled ? 0.5 : 1 },
        props.style as any,
      ]}
    >
      {props.children}
    </Pressable>
  );
};
```

#### **Molecules** (`src/components/molecules/`)

- Simple combinations of atoms
- Examples: `InitialLoadingScreen`, `ScreenWithoutHeader`

#### **Organisms** (`src/components/organisms/`)

- Complex components that form distinct sections
- Examples: `Camera`, `MyTabBar`

### 2. Navigation Architecture

#### **Stack Navigation Structure**

```tsx
MainStack (Root)
├── Initial Setup Flow (Conditional)
│   ├── NameInput Screen
│   └── AmountInput Screen
└── Main App Flow (Conditional)
    ├── MainBottomTabs
    │   ├── Home Tab
    │   ├── CustomButton Tab
    │   └── Transactions Tab
    └── AddTransaction (Modal)
```

#### **Navigation Flow Logic**

```tsx
// MainStack.tsx - Conditional navigation based on setup state
const MainStack = () => {
  const isInitialSetupDone = useAccountStore(
    (state) => state.isInitialSetupDone
  );

  return (
    <Stack.Navigator>
      {!isInitialSetupDone ? (
        // Initial Setup Screens
        <>
          <Stack.Screen name="NameInput" component={InitialAccountNameSetup} />
          <Stack.Screen
            name="AmountInput"
            component={InitialAccountAmountSetup}
          />
        </>
      ) : (
        // Main App Screens
        <>
          <Stack.Screen name="MainBottomTabs" component={MainBottomTabs} />
          <Stack.Screen name="AddTransaction" component={AddTransaction} />
        </>
      )}
    </Stack.Navigator>
  );
};
```

### 3. State Management Architecture

#### **Zustand Store Pattern**

```tsx
// Store Structure
type StoreState = {
  // State properties
  data: DataType[];
  isLoading: boolean;
};

type StoreActions = {
  // Action methods
  setData: (data: DataType[]) => void;
  updateItem: (id: string, updates: Partial<DataType>) => void;
};

// Combined store type
type Store = StoreState & StoreActions;
```

#### **Persistence Integration**

```tsx
// accountsStore.ts - Example with persistence
const useAccountStore = create<AccountStore>()(
  persist(
    (set, get) => ({
      // State and actions
    }),
    {
      name: "account-storage",
      storage: createJSONStorage(zustandStorage),
    }
  )
);
```

### 4. Type System Architecture

#### **Modular Type Organization**

```typescript
// types/index.d.ts - Central type exports
export * from "./navigation.d";
export * from "./accounts.d";
export * from "./categories.d";
export * from "./transactions.d";
```

#### **Navigation Type Safety**

```typescript
// Global navigation type augmentation
declare global {
  namespace ReactNavigation {
    interface RootParamList extends TRootStackParamList {}
  }
}
```

## Key Architectural Decisions

### 1. **Storage Strategy**

- **Primary**: MMKV for high-performance local storage
- **State Persistence**: Zustand persistence middleware
- **Benefits**: Fast app startup, offline functionality

### 2. **Theme Architecture**

- **Base**: Material Design 3 with React Native Paper
- **Customization**: JSON-based theme overrides
- **Dynamic**: Automatic dark/light mode switching

### 3. **Navigation Strategy**

- **Conditional Rendering**: Different navigation stacks based on app state
- **Type Safety**: Full TypeScript integration with React Navigation
- **Performance**: Native stack navigator for optimal performance

### 4. **Component Strategy**

- **Atomic Design**: Scalable component hierarchy
- **Reusability**: Shared components across features
- **Props Interface**: Consistent prop patterns

### 5. **State Management Strategy**

- **Zustand**: Lightweight, performant state management
- **Store Separation**: Feature-based store organization
- **Persistence**: Selective state persistence

## Performance Considerations

### 1. **Bundle Optimization**

- Tree-shakeable imports
- Lazy loading of heavy components
- Optimized asset loading

### 2. **Render Optimization**

- Zustand's selector pattern for targeted re-renders
- React.memo for expensive components
- Efficient FlatList implementations

### 3. **Storage Performance**

- MMKV for synchronous, fast storage operations
- Minimal data serialization/deserialization
- Efficient state updates

## Scalability Features

### 1. **Modular Architecture**

- Feature-based organization
- Clear separation of concerns
- Easy feature addition/removal

### 2. **Type Safety**

- Comprehensive TypeScript coverage
- Runtime type checking where needed
- Consistent interfaces

### 3. **Internationalization Ready**

- i18next integration
- Namespace-based translation organization
- Dynamic language switching support

### 4. **Testing Architecture**

- Jest configuration
- Component testing setup
- Store testing capabilities

## Development Guidelines

### 1. **File Naming Conventions**

- **Components**: PascalCase (e.g., `UserProfile.tsx`)
- **Hooks**: camelCase with 'use' prefix (e.g., `useGetTransactions.ts`)
- **Stores**: camelCase with 'Store' suffix (e.g., `accountsStore.ts`)
- **Types**: camelCase with '.d.ts' extension

### 2. **Import Organization**

```tsx
// 1. React and React Native imports
import React from "react";
import { View, Text } from "react-native";

// 2. Third-party imports
import { useNavigation } from "@react-navigation/native";

// 3. Internal imports (absolute paths)
import { useAccountStore } from "../stores/accountsStore";
import { TAccount } from "../types";
```

### 3. **Component Structure**

```tsx
// Type definitions
type ComponentProps = {
  // Props interface
};

// Component implementation
const ComponentName = ({ prop1, prop2 }: ComponentProps) => {
  // Hooks
  // State
  // Effects
  // Handlers
  // Render
};

// Default export
export default ComponentName;
```

This architecture provides a solid foundation for building scalable React Native applications while maintaining code quality, performance, and developer experience.
