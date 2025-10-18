# Component Guidelines 🧩

## Overview

ExpenseManager follows atomic design principles for component organization, creating a scalable and maintainable component architecture. This guide covers component structure, patterns, and best practices used throughout the application.

## Component Architecture

### 1. **Atomic Design Structure**

```
src/components/
├── atoms/           # Basic building blocks
├── molecules/       # Simple combinations of atoms
├── organisms/       # Complex components
└── index.ts        # Component exports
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

**Other Atom Examples:**

```tsx
// Button variations
const PrimaryButton = ({ children, ...props }) => (
  <Button mode="contained" {...props}>
    {children}
  </Button>
);

const SecondaryButton = ({ children, ...props }) => (
  <Button mode="outlined" {...props}>
    {children}
  </Button>
);

// Text variations
const HeadlineText = ({ children, ...props }) => (
  <Text variant="headlineMedium" {...props}>
    {children}
  </Text>
);

const BodyText = ({ children, ...props }) => (
  <Text variant="bodyMedium" {...props}>
    {children}
  </Text>
);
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

```tsx
// src/components/molecules/ScreenWithoutHeader.tsx
import React from "react";
import { View, ViewProps } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { gs } from "../../common/styles";
import { spacing } from "../../../theme";

interface ScreenWithoutHeaderProps extends ViewProps {
  children: React.ReactNode;
  safeArea?: boolean;
}

const ScreenWithoutHeader = ({
  children,
  safeArea = true,
  style,
  ...props
}: ScreenWithoutHeaderProps) => {
  const Container = safeArea ? SafeAreaView : View;

  return (
    <Container style={[gs.fullFlex]}>
      <View style={[gs.fullFlex, { padding: spacing.md }, style]} {...props}>
        {children}
      </View>
    </Container>
  );
};

export default ScreenWithoutHeader;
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

## Component Patterns

### 1. **Props Interface Pattern**

```tsx
// Always define props interface
interface ComponentProps {
  // Required props
  title: string;
  onPress: () => void;

  // Optional props with defaults
  subtitle?: string;
  disabled?: boolean;
  variant?: "primary" | "secondary";

  // Style props
  style?: ViewStyle;
  contentStyle?: ViewStyle;

  // Children
  children?: React.ReactNode;
}

const MyComponent = ({
  title,
  onPress,
  subtitle,
  disabled = false,
  variant = "primary",
  style,
  contentStyle,
  children,
}: ComponentProps) => {
  // Component implementation
};
```

### 2. **Forwarded Ref Pattern**

```tsx
import React, { forwardRef } from "react";
import { TextInput, TextInputProps } from "react-native";

interface CustomInputProps extends TextInputProps {
  label: string;
  error?: string;
}

const CustomInput = forwardRef<TextInput, CustomInputProps>(
  ({ label, error, style, ...props }, ref) => {
    return (
      <View>
        <Text>{label}</Text>
        <TextInput ref={ref} style={[defaultStyles.input, style]} {...props} />
        {error && <Text style={defaultStyles.error}>{error}</Text>}
      </View>
    );
  }
);

CustomInput.displayName = "CustomInput";
export default CustomInput;
```

### 3. **Compound Component Pattern**

```tsx
// Card component with sub-components
interface CardProps {
  children: React.ReactNode;
  style?: ViewStyle;
}

const Card = ({ children, style }: CardProps) => {
  return <Surface style={[defaultStyles.card, style]}>{children}</Surface>;
};

const CardHeader = ({
  children,
  style,
}: {
  children: React.ReactNode;
  style?: ViewStyle;
}) => <View style={[defaultStyles.cardHeader, style]}>{children}</View>;

const CardContent = ({
  children,
  style,
}: {
  children: React.ReactNode;
  style?: ViewStyle;
}) => <View style={[defaultStyles.cardContent, style]}>{children}</View>;

const CardActions = ({
  children,
  style,
}: {
  children: React.ReactNode;
  style?: ViewStyle;
}) => <View style={[defaultStyles.cardActions, style]}>{children}</View>;

// Attach sub-components
Card.Header = CardHeader;
Card.Content = CardContent;
Card.Actions = CardActions;

// Usage
<Card>
  <Card.Header>
    <Text>Title</Text>
  </Card.Header>
  <Card.Content>
    <Text>Content</Text>
  </Card.Content>
  <Card.Actions>
    <Button>Action</Button>
  </Card.Actions>
</Card>;
```

### 4. **Render Prop Pattern**

```tsx
interface DataLoaderProps<T> {
  data: T[] | null;
  loading: boolean;
  error: string | null;
  children: (props: {
    data: T[] | null;
    loading: boolean;
    error: string | null;
  }) => React.ReactNode;
}

const DataLoader = <T,>({
  data,
  loading,
  error,
  children,
}: DataLoaderProps<T>) => {
  return <>{children({ data, loading, error })}</>;
};

// Usage
<DataLoader data={transactions} loading={loading} error={error}>
  {({ data, loading, error }) => {
    if (loading) return <LoadingSpinner />;
    if (error) return <ErrorMessage error={error} />;
    if (!data?.length) return <EmptyState />;
    return <TransactionList transactions={data} />;
  }}
</DataLoader>;
```

## Specialized Components

### 1. **Transaction Components**

```tsx
// src/components/RenderTransaction.tsx
import React from "react";
import { View, TouchableOpacity } from "react-native";
import { Text, Card } from "react-native-paper";
import { format } from "date-fns";
import { TTransaction } from "../types";
import { useAppTheme } from "../theme";
import { spacing } from "../theme";

interface RenderTransactionProps {
  transaction: TTransaction;
  onPress?: (transaction: TTransaction) => void;
  showAccount?: boolean;
}

const RenderTransaction = ({
  transaction,
  onPress,
  showAccount = false,
}: RenderTransactionProps) => {
  const theme = useAppTheme();

  const isIncome = transaction.type === "income";
  const amountColor = isIncome ? theme.colors.success : theme.colors.error;

  return (
    <TouchableOpacity onPress={() => onPress?.(transaction)}>
      <Card style={{ marginBottom: spacing.sm }}>
        <Card.Content>
          <View
            style={{ flexDirection: "row", justifyContent: "space-between" }}
          >
            <View style={{ flex: 1 }}>
              <Text variant="bodyLarge">{transaction.description}</Text>
              <Text
                variant="bodySmall"
                style={{ color: theme.colors.onSurfaceVariant }}
              >
                {transaction.category}
              </Text>
              {showAccount && (
                <Text variant="bodySmall">
                  Account: {transaction.accountId}
                </Text>
              )}
              <Text variant="bodySmall" style={{ marginTop: spacing.xs }}>
                {format(transaction.date, "MMM dd, yyyy")}
              </Text>
            </View>
            <View style={{ alignItems: "flex-end" }}>
              <Text variant="titleMedium" style={{ color: amountColor }}>
                {isIncome ? "+" : "-"}${transaction.amount.toFixed(2)}
              </Text>
            </View>
          </View>
        </Card.Content>
      </Card>
    </TouchableOpacity>
  );
};

export default RenderTransaction;
```

### 2. **List Components**

```tsx
// src/components/RenderTransactions.tsx
import React from "react";
import { FlatList, View } from "react-native";
import { Text } from "react-native-paper";
import RenderTransaction from "./RenderTransaction";
import { TTransaction } from "../types";
import { gs } from "../common/styles";

interface RenderTransactionsProps {
  transactions: TTransaction[];
  onTransactionPress?: (transaction: TTransaction) => void;
  showAccount?: boolean;
  emptyMessage?: string;
}

const RenderTransactions = ({
  transactions,
  onTransactionPress,
  showAccount = false,
  emptyMessage = "No transactions found",
}: RenderTransactionsProps) => {
  if (!transactions.length) {
    return (
      <View style={[gs.fullFlex, gs.centerItems]}>
        <Text variant="bodyLarge">{emptyMessage}</Text>
      </View>
    );
  }

  return (
    <FlatList
      data={transactions}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <RenderTransaction
          transaction={item}
          onPress={onTransactionPress}
          showAccount={showAccount}
        />
      )}
      showsVerticalScrollIndicator={false}
    />
  );
};

export default RenderTransactions;
```

## Form Components

### 1. **Input Components**

```tsx
// Custom text input with validation
interface ValidatedInputProps extends TextInputProps {
  label: string;
  error?: string;
  required?: boolean;
}

const ValidatedInput = ({
  label,
  error,
  required = false,
  style,
  ...props
}: ValidatedInputProps) => {
  const theme = useAppTheme();

  return (
    <View style={{ marginBottom: spacing.md }}>
      <Text variant="labelLarge" style={{ marginBottom: spacing.xs }}>
        {label}
        {required && <Text style={{ color: theme.colors.error }}>*</Text>}
      </Text>
      <TextInput
        style={[
          {
            borderWidth: 1,
            borderColor: error ? theme.colors.error : theme.colors.outline,
            borderRadius: borderRadius.md,
            padding: spacing.md,
          },
          style,
        ]}
        {...props}
      />
      {error && (
        <Text
          variant="bodySmall"
          style={{ color: theme.colors.error, marginTop: spacing.xs }}
        >
          {error}
        </Text>
      )}
    </View>
  );
};
```

### 2. **Dropdown Components**

```tsx
import { Dropdown } from "react-native-element-dropdown";

interface DropdownInputProps {
  label: string;
  data: { label: string; value: string }[];
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
  error?: string;
}

const DropdownInput = ({
  label,
  data,
  value,
  onChange,
  placeholder = "Select...",
  error,
}: DropdownInputProps) => {
  const theme = useAppTheme();

  return (
    <View style={{ marginBottom: spacing.md }}>
      <Text variant="labelLarge" style={{ marginBottom: spacing.xs }}>
        {label}
      </Text>
      <Dropdown
        data={data}
        labelField="label"
        valueField="value"
        placeholder={placeholder}
        value={value}
        onChange={(item) => onChange(item.value)}
        style={{
          borderWidth: 1,
          borderColor: error ? theme.colors.error : theme.colors.outline,
          borderRadius: borderRadius.md,
          padding: spacing.md,
        }}
      />
      {error && (
        <Text
          variant="bodySmall"
          style={{ color: theme.colors.error, marginTop: spacing.xs }}
        >
          {error}
        </Text>
      )}
    </View>
  );
};
```

## Component Testing

### 1. **Unit Testing Components**

```typescript
import React from "react";
import { render, fireEvent } from "@testing-library/react-native";
import { PaperProvider } from "react-native-paper";
import RenderTransaction from "../RenderTransaction";
import { CombinedDefaultTheme } from "../../theme";

const mockTransaction = {
  id: "1",
  accountId: "acc1",
  amount: 100,
  description: "Test Transaction",
  category: "Food",
  type: "expense" as const,
  date: new Date("2023-01-01"),
};

const renderWithTheme = (component: React.ReactElement) => {
  return render(
    <PaperProvider theme={CombinedDefaultTheme}>{component}</PaperProvider>
  );
};

describe("RenderTransaction", () => {
  it("renders transaction correctly", () => {
    const { getByText } = renderWithTheme(
      <RenderTransaction transaction={mockTransaction} />
    );

    expect(getByText("Test Transaction")).toBeTruthy();
    expect(getByText("Food")).toBeTruthy();
    expect(getByText("-$100.00")).toBeTruthy();
  });

  it("calls onPress when pressed", () => {
    const onPressMock = jest.fn();
    const { getByText } = renderWithTheme(
      <RenderTransaction transaction={mockTransaction} onPress={onPressMock} />
    );

    fireEvent.press(getByText("Test Transaction"));
    expect(onPressMock).toHaveBeenCalledWith(mockTransaction);
  });
});
```

### 2. **Snapshot Testing**

```typescript
import React from "react";
import renderer from "react-test-renderer";
import PressableWithFeedback from "../PressableWithFeedback";

describe("PressableWithFeedback", () => {
  it("renders correctly", () => {
    const tree = renderer
      .create(
        <PressableWithFeedback>
          <Text>Test</Text>
        </PressableWithFeedback>
      )
      .toJSON();
    expect(tree).toMatchSnapshot();
  });
});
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
- **Platform Differences**: Handle iOS/Android differences appropriately

### 5. **Error Handling**

- **PropTypes/TypeScript**: Use type checking for props validation
- **Error Boundaries**: Implement error boundaries for critical components
- **Graceful Degradation**: Handle missing or invalid data gracefully
- **Loading States**: Provide loading states for async operations

This component architecture provides a scalable foundation for building consistent, reusable, and maintainable UI components in ExpenseManager.
