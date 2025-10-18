# Styling & Theming Guide 🎨

## Overview

ExpenseManager implements a comprehensive theming system that combines Material Design 3 principles with custom styling for a cohesive, modern user experience. The theming system supports both light and dark modes with automatic system preference detection.

## Theme Architecture

### 1. **Theme Configuration Structure**

```typescript
// theme.ts - Main theme configuration
import {
  MD3DarkTheme,
  MD3LightTheme,
  adaptNavigationTheme,
} from "react-native-paper";
import MaterialTheme from "./theme_one.json";

// Custom theme extending Material Design 3
const CustomLight = {
  ...MD3LightTheme,
  version: 3,
  colors: {
    ...MD3LightTheme.colors,
    ...MaterialTheme.light.colors, // Override with custom colors
  },
};

const CustomDark = {
  ...MD3DarkTheme,
  version: 3,
  colors: {
    ...MD3DarkTheme.colors,
    ...MaterialTheme.dark.colors,
  },
};
```

### 2. **Material Design Theme Override**

The app uses a JSON-based theme configuration (`theme_one.json`) that overrides default Material Design colors:

```json
{
  "light": {
    "colors": {
      "primary": "rgb(77, 68, 227)",
      "onPrimary": "rgb(255, 255, 255)",
      "primaryContainer": "rgb(226, 223, 255)",
      "secondary": "rgb(17, 96, 164)",
      "tertiary": "rgb(0, 110, 47)",
      "background": "rgb(255, 251, 255)",
      "surface": "rgb(255, 251, 255)",
      // Custom success colors
      "success": "rgb(0, 110, 47)",
      "onSuccess": "rgb(255, 255, 255)",
      "successContainer": "rgb(107, 255, 143)",
      "onSuccessContainer": "rgb(0, 33, 9)"
    }
  },
  "dark": {
    "colors": {
      "primary": "rgb(195, 192, 255)",
      "onPrimary": "rgb(29, 0, 165)",
      "primaryContainer": "rgb(51, 35, 204)"
      // ... dark theme variants
    }
  }
}
```

## Design System Constants

### 1. **Spacing Scale**

```typescript
export const spacing = {
  xs: 4, // Extra small spacing
  sm: 8, // Small spacing
  md: 16, // Medium spacing (default)
  lg: 24, // Large spacing
  xl: 30, // Extra large spacing
  xxl: 34, // 2X large spacing
  xxxl: 40, // 3X large spacing
} as const;
```

**Usage Guidelines:**

- **xs (4px)**: Fine adjustments, tight spacing
- **sm (8px)**: Close related elements, compact layouts
- **md (16px)**: Standard component spacing, default margins
- **lg (24px)**: Section separators, card padding
- **xl+ (30-40px)**: Screen margins, major section gaps

### 2. **Typography Scale**

```typescript
export const textSize = {
  xs: 12, // Captions, labels
  sm: 14, // Body text, secondary content
  md: 16, // Primary body text
  lg: 20, // Subheadings, important text
  xl: 24, // Page titles, major headings
  xxl: 28, // Large display text
  xxxl: 32, // Hero text, splash screens
} as const;
```

### 3. **Border Radius System**

```typescript
export const borderRadius = {
  none: 0, // No rounding
  xs: 2, // Subtle rounding
  sm: 4, // Small rounding
  md: 8, // Standard rounding
  lg: 12, // Large rounding
  xl: 16, // Extra large rounding
  xxl: 20, // Very large rounding
  round: 50, // Circular elements
  pill: 999, // Pill-shaped buttons
} as const;
```

## Global Styles

### 1. **Common Style Patterns**

```typescript
// src/common/styles.ts
export const gs = StyleSheet.create({
  fontBold: {
    fontWeight: "bold",
  },
  flexRow: {
    flexDirection: "row",
  },
  fullFlex: {
    flex: 1,
  },
  centerText: {
    textAlign: "center",
  },
  centerItems: {
    justifyContent: "center",
    alignItems: "center",
  },
  itemsCenter: {
    alignItems: "center",
  },
  justifyCenter: {
    justifyContent: "center",
  },
});
```

### 2. **Usage Examples**

```tsx
import { gs } from "../common/styles";
import { spacing, textSize, borderRadius } from "../theme";

const MyComponent = () => {
  return (
    <View style={[gs.fullFlex, gs.centerItems]}>
      <Text style={[gs.fontBold, { fontSize: textSize.lg }]}>Welcome</Text>
      <View
        style={{
          padding: spacing.md,
          borderRadius: borderRadius.lg,
          marginTop: spacing.lg,
        }}
      >
        {/* Content */}
      </View>
    </View>
  );
};
```

## Theme Integration

### 1. **App-Level Theme Setup**

```tsx
// App.tsx - Root theme provider
import { useColorScheme } from "react-native";
import { PaperProvider } from "react-native-paper";
import { CombinedDarkTheme, CombinedDefaultTheme } from "./theme";

const App = () => {
  const theme = useColorScheme();

  return (
    <SafeAreaProvider>
      <PaperProvider
        theme={theme === "dark" ? CombinedDarkTheme : CombinedDefaultTheme}
      >
        <Main />
      </PaperProvider>
    </SafeAreaProvider>
  );
};
```

### 2. **Navigation Theme Integration**

```tsx
// Main.tsx - Navigation theme
import { NavigationContainer } from "@react-navigation/native";

const Main = () => {
  const theme = useColorScheme();

  return (
    <NavigationContainer
      theme={theme === "dark" ? CombinedDarkTheme : CombinedDefaultTheme}
    >
      <MainStack />
    </NavigationContainer>
  );
};
```

### 3. **Component-Level Theme Usage**

```tsx
import { useAppTheme } from "../theme";

const ThemedComponent = () => {
  const theme = useAppTheme();

  return (
    <View
      style={{
        backgroundColor: theme.colors.surface,
        borderColor: theme.colors.outline,
      }}
    >
      <Text style={{ color: theme.colors.onSurface }}>Themed content</Text>
    </View>
  );
};
```

## Material Design 3 Components

### 1. **Button Variants**

```tsx
import { Button } from 'react-native-paper';

// Primary button (filled)
<Button mode="contained">Primary Action</Button>

// Secondary button (outlined)
<Button mode="outlined">Secondary Action</Button>

// Text button
<Button mode="text">Text Action</Button>

// Elevated button
<Button mode="elevated">Elevated Action</Button>
```

### 2. **Surface Components**

```tsx
import { Card, Surface } from 'react-native-paper';

// Card with elevation
<Card>
  <Card.Content>
    {/* Content */}
  </Card.Content>
</Card>

// Custom surface
<Surface elevation={2} style={{ padding: spacing.md }}>
  {/* Content */}
</Surface>
```

## Custom Component Styling

### 1. **PressableWithFeedback Component**

```tsx
// Enhanced pressable with visual feedback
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
```

### 2. **Usage Pattern**

```tsx
import PressableWithFeedback from "../components/atoms/PressableWithFeedback";

<PressableWithFeedback
  onPress={handlePress}
  style={{
    backgroundColor: theme.colors.primary,
    padding: spacing.md,
    borderRadius: borderRadius.lg,
  }}
>
  <Text style={{ color: theme.colors.onPrimary }}>Press me</Text>
</PressableWithFeedback>;
```

## Color Usage Guidelines

### 1. **Primary Colors**

- **primary**: Main brand color, primary actions
- **onPrimary**: Text/icons on primary background
- **primaryContainer**: Subtle primary backgrounds
- **onPrimaryContainer**: Content on primary containers

### 2. **Surface Colors**

- **surface**: Main content backgrounds
- **onSurface**: Text/icons on surfaces
- **surfaceVariant**: Alternative surface backgrounds
- **onSurfaceVariant**: Content on surface variants

### 3. **Semantic Colors**

- **error/onError**: Error states and messages
- **success/onSuccess**: Success states (custom addition)
- **outline**: Borders and dividers
- **shadow**: Drop shadows and elevation

## Responsive Design

### 1. **Dynamic Spacing**

```tsx
import { Dimensions } from "react-native";

const { width } = Dimensions.get("window");

const dynamicSpacing = {
  horizontal: width > 400 ? spacing.lg : spacing.md,
  vertical: spacing.md,
};
```

### 2. **Adaptive Typography**

```tsx
const adaptiveTextSize = width > 400 ? textSize.lg : textSize.md;
```

## Theming Best Practices

### 1. **Consistent Color Usage**

- Always use theme colors instead of hardcoded values
- Use semantic color names for better maintenance
- Test both light and dark themes during development

### 2. **Spacing Consistency**

- Use the predefined spacing scale
- Maintain consistent spacing relationships
- Use relative spacing for better scalability

### 3. **Component Theming**

- Extend theme types when adding custom colors
- Use the `useAppTheme` hook for type-safe theme access
- Follow Material Design 3 guidelines for component styling

### 4. **Performance Considerations**

- Memoize complex style calculations
- Use StyleSheet.create for static styles
- Minimize theme-dependent re-renders

## Extending the Theme

### 1. **Adding Custom Colors**

```typescript
// In theme_one.json
{
  "light": {
    "colors": {
      // ... existing colors
      "warning": "rgb(255, 152, 0)",
      "onWarning": "rgb(0, 0, 0)",
      "warningContainer": "rgb(255, 224, 178)",
      "onWarningContainer": "rgb(102, 46, 0)"
    }
  }
}
```

### 2. **Extending Theme Types**

```typescript
// Extend the theme type for custom properties
export type AppTheme = typeof CustomDark & {
  spacing: typeof spacing;
  textSize: typeof textSize;
  borderRadius: typeof borderRadius;
};
```

### 3. **Using Extended Theme**

```tsx
const theme = useAppTheme();

// Access custom properties
const customSpacing = theme.spacing.lg;
const customTextSize = theme.textSize.xl;
```

This theming system provides a flexible, maintainable approach to styling that scales with your application while maintaining design consistency and accessibility standards.
