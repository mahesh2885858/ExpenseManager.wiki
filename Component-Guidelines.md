# Component Guidelines

## Overview

ExpenseManager follows atomic design principles for component organization, creating a scalable and maintainable component architecture. This guide covers component structure, patterns, and best practices used throughout the application.

## Component Architecture

### 1. **Atomic Design Structure**

```
src/components/
├── atoms/           # Basic building blocks
├── molecules/       # Simple combinations of atoms
├── organisms/       # Complex components
└── index.ts         # Component exports
```

#### **Atoms** - Basic Building Blocks

Atoms are the foundational components that cannot be broken down further:

```tsx
// src/components/atoms/PressableWithFeedback.tsx
import React from "react";
import { Pressable, PressableProps } from "react-native";

const PressableWithFeedback = (props: PressableProps) => {
  return (
    <Pressable
      {...props}
      style={({ pressed }) => [
        {
          opacity: pressed ? 0.6 : props.disabled ? 0.5 : 1,
        },
        props.style as any,
      ]}
    >
      {props.children}
    </Pressable>
  );
};

export default PressableWithFeedback;
```

#### **Molecules** - Simple Combinations

Molecules combine atoms to create simple, reusable components:

```tsx
// src/components/molecules/InitialLoadingScreen.tsx
import React from "react";
import { View } from "react-native";
import { ActivityIndicator, Text } from "react-native-paper";
import { gs } from "../../common/styles";
import { spacing } from "../../../theme";

type InitialLoadingScreenProps = {
  message?: string;
};

const InitialLoadingScreen = ({
  message = "Loading...",
}: InitialLoadingScreenProps) => {
  return (
    <View style={[gs.fullFlex, gs.centerItems]}>
      <ActivityIndicator size="large" />
      <Text variant="bodyLarge" style={{ marginTop: spacing.md }}>
        {message}
      </Text>
    </View>
  );
};

export default InitialLoadingScreen;
```

#### **Organisms** - Complex Components

Organisms are complex components that form distinct sections of the interface:

```tsx
// src/components/organisms/MyTabBar.tsx
import React from "react";
import { View, TouchableOpacity } from "react-native";
import { Text, Icon } from "react-native-paper";
import { BottomTabBarProps } from "@react-navigation/bottom-tabs";
import { useAppTheme } from "../../theme";
import { gs } from "../common/styles";

const MyTabBar = ({ state, descriptors, navigation }: BottomTabBarProps) => {
  const theme = useAppTheme();

  return (
    <View
      style={{
        flexDirection: "row",
        backgroundColor: theme.colors.surface,
        borderTopWidth: 1,
        borderTopColor: theme.colors.outline,
      }}
    >
      {state.routes.map((route, index) => {
        const { options } = descriptors[route.key];
        const label = options.tabBarLabel ?? options.title ?? route.name;
        const isFocused = state.index === index;

        const onPress = () => {
          const event = navigation.emit({
            type: "tabPress",
            target: route.key,
            canPreventDefault: true,
          });

          if (!isFocused && !event.defaultPrevented) {
            navigation.navigate(route.name);
          }
        };

        return (
          <TouchableOpacity
            key={route.key}
            onPress={onPress}
            style={[gs.fullFlex, gs.centerItems, { paddingVertical: 12 }]}
          >
            <Icon
              source={
                options.tabBarIcon?.({ focused: isFocused, color: "", size: 0 })
                  ?.props.name || "home"
              }
              size={24}
              color={
                isFocused ? theme.colors.primary : theme.colors.onSurfaceVariant
              }
            />
            <Text
              variant="labelSmall"
              style={{
                color: isFocused
                  ? theme.colors.primary
                  : theme.colors.onSurfaceVariant,
                marginTop: 4,
              }}
            >
              {label}
            </Text>
          </TouchableOpacity>
        );
      })}
    </View>
  );
};

export default MyTabBar;
```

## Best Practices

### 1. **Component Design**

- **Single Responsibility**: Each component should have one clear purpose
- **Composition over Inheritance**: Use composition to build complex components
- **Props Interface**: Always define clear TypeScript interfaces for props
- **Default Props**: Provide sensible defaults for optional props

### 2. **Performance**

- **React.memo**: Memoize components that receive stable props
- **useMemo/useCallback**: Memoize expensive calculations and callbacks
- **FlatList**: Use FlatList for large lists instead of ScrollView
- **Image Optimization**: Optimize images and use proper resize modes

### 3. **Accessibility**

- **Accessibility Labels**: Provide meaningful accessibility labels
- **Touch Targets**: Ensure touch targets are at least 44x44 points
- **Screen Reader**: Test with screen readers
- **Color Contrast**: Ensure sufficient color contrast

### 4. **Styling**

- **Theme Consistency**: Use theme colors and spacing consistently
- **Style Props**: Accept style props for customization
- **Responsive Design**: Consider different screen sizes

### 5. **Error Handling**

- **PropTypes/TypeScript**: Use type checking for props validation
- **Error Boundaries**: Implement error boundaries for critical components
- **Graceful Degradation**: Handle missing or invalid data gracefully
- **Loading States**: Provide loading states for async operations

This component architecture provides a scalable foundation for building consistent, reusable, and maintainable UI components in ExpenseManager.
