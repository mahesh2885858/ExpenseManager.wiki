# Internationalization Guide 🌍

## Overview

ExpenseManager uses i18next for comprehensive internationalization (i18n) support, enabling the app to support multiple languages and locales. The current implementation provides a robust foundation for adding new languages and managing translations efficiently.

## Architecture

### 1. **i18next Configuration**

```typescript
// src/translations/i18n.ts
import i18n from "i18next";
import { initReactI18next } from "react-i18next";
import { resources } from ".";

i18n
  .use(initReactI18next) // React integration
  .init({
    resources, // Translation resources
    lng: "en", // Default language
    compatibilityJSON: "v4", // Android compatibility
    interpolation: {
      escapeValue: false, // React already prevents XSS
    },
  });

export default i18n;
```

### 2. **Resource Management**

```typescript
// src/translations/index.ts
import en from "./lang/en";

export const resources = {
  en: {
    ...en,
    translation: en, // Default namespace fallback
  },
};
```

### 3. **App Integration**

```tsx
// App.tsx - Initialize i18n
import "./src/translations/i18n"; // Must be imported before other components
```

## Translation Structure

### 1. **Namespace Organization**

The translation files are organized using namespaces for better structure and maintainability:

```typescript
// src/translations/lang/en.ts
export default {
  common: {
    home: "Home",
    loading: "Loading",
    next: "Next",
    done: "Done",
    save: "Save",
    optional: "Optional",
    amount: "Amount",
  },
  // Additional namespaces can be added here
  forms: {
    namePlaceholder: "Name",
    amountPlaceholder: "Initial amount",
    pickName: "Pick a name",
  },
  navigation: {
    home: "Home",
    transactions: "Transactions",
    addTransaction: "Add Transaction",
  },
  // ... more namespaces
};
```

### 2. **Recommended Namespace Structure**

```typescript
export default {
  // Common UI elements used across the app
  common: {
    save: "Save",
    cancel: "Cancel",
    delete: "Delete",
    edit: "Edit",
    loading: "Loading",
    error: "Error",
    success: "Success",
  },

  // Navigation-related translations
  navigation: {
    home: "Home",
    transactions: "Transactions",
    accounts: "Accounts",
    settings: "Settings",
  },

  // Form-related translations
  forms: {
    validation: {
      required: "This field is required",
      invalidEmail: "Please enter a valid email",
      minLength: "Minimum {{count}} characters required",
    },
    placeholders: {
      name: "Enter name",
      amount: "Enter amount",
      description: "Enter description",
    },
  },

  // Screen-specific translations
  screens: {
    home: {
      title: "Dashboard",
      welcomeMessage: "Welcome back, {{name}}!",
      totalBalance: "Total Balance",
    },
    transactions: {
      title: "Transactions",
      noTransactions: "No transactions found",
      addTransaction: "Add Transaction",
    },
  },

  // Error messages
  errors: {
    network: "Network connection error",
    generic: "Something went wrong",
    notFound: "Item not found",
  },
};
```

## Using Translations in Components

### 1. **Basic Usage with useTranslation Hook**

```tsx
import React from "react";
import { Text, View } from "react-native";
import { useTranslation } from "react-i18next";

const MyComponent = () => {
  const { t } = useTranslation();

  return (
    <View>
      <Text>{t("common.home")}</Text>
      <Text>{t("common.loading")}</Text>
    </View>
  );
};
```

### 2. **Using Namespaces**

```tsx
import React from "react";
import { useTranslation } from "react-i18next";

const FormComponent = () => {
  // Specify namespace for better organization
  const { t } = useTranslation("forms");

  return (
    <View>
      <Text>{t("validation.required")}</Text>
      <TextInput placeholder={t("placeholders.name")} />
    </View>
  );
};

// Alternative: Use multiple namespaces
const MultiNamespaceComponent = () => {
  const { t } = useTranslation(["common", "forms"]);

  return (
    <View>
      <Text>{t("common.save")}</Text>
      <Text>{t("forms.validation.required")}</Text>
    </View>
  );
};
```

### 3. **Interpolation (Dynamic Values)**

```tsx
const WelcomeComponent = ({ userName }: { userName: string }) => {
  const { t } = useTranslation();

  return <Text>{t("screens.home.welcomeMessage", { name: userName })}</Text>;
};

// Translation file:
// welcomeMessage: 'Welcome back, {{name}}!'
```

### 4. **Pluralization**

```tsx
const CounterComponent = ({ count }: { count: number }) => {
  const { t } = useTranslation();

  return <Text>{t("items", { count })}</Text>;
};

// Translation file:
// items_zero: 'No items'
// items_one: '{{count}} item'
// items_other: '{{count}} items'
```

### 5. **Translation with React Native Paper Components**

```tsx
import { Button, Text } from "react-native-paper";
import { useTranslation } from "react-i18next";

const ThemedComponent = () => {
  const { t } = useTranslation();

  return (
    <View>
      <Text variant="headlineMedium">{t("screens.home.title")}</Text>
      <Button mode="contained">{t("common.save")}</Button>
    </View>
  );
};
```

## Adding New Languages

### 1. **Create Language File**

```typescript
// src/translations/lang/es.ts (Spanish example)
export default {
  common: {
    home: "Inicio",
    loading: "Cargando",
    next: "Siguiente",
    done: "Hecho",
    save: "Guardar",
    optional: "Opcional",
    amount: "Cantidad",
  },
  forms: {
    namePlaceholder: "Nombre",
    amountPlaceholder: "Cantidad inicial",
    pickName: "Elige un nombre",
  },
  // ... rest of translations
};
```

### 2. **Update Resource Configuration**

```typescript
// src/translations/index.ts
import en from "./lang/en";
import es from "./lang/es";

export const resources = {
  en: {
    ...en,
    translation: en,
  },
  es: {
    ...es,
    translation: es,
  },
};
```

### 3. **Language Detection and Switching**

```tsx
import { useTranslation } from "react-i18next";

const LanguageSelector = () => {
  const { i18n } = useTranslation();

  const changeLanguage = (language: string) => {
    i18n.changeLanguage(language);
  };

  return (
    <View>
      <Button onPress={() => changeLanguage("en")}>English</Button>
      <Button onPress={() => changeLanguage("es")}>Español</Button>
    </View>
  );
};
```

### 4. **Automatic Language Detection**

```typescript
// Enhanced i18n configuration with detection
import { initReactI18next } from "react-i18next";
import { getLocales } from "react-native-localize";

const deviceLanguage = getLocales()[0].languageCode;

i18n.use(initReactI18next).init({
  resources,
  lng: deviceLanguage || "en", // Use device language or fallback to English
  fallbackLng: "en",
  compatibilityJSON: "v4",
  interpolation: {
    escapeValue: false,
  },
});
```

## Advanced i18n Features

### 1. **Nested Translations**

```typescript
// Translation file
export default {
  user: {
    profile: {
      settings: {
        privacy: "Privacy Settings",
        notifications: "Notification Preferences",
      },
    },
  },
};

// Usage
const { t } = useTranslation();
<Text>{t("user.profile.settings.privacy")}</Text>;
```

### 2. **Array Translations**

```typescript
// Translation file
export default {
  weekdays: [
    "Monday",
    "Tuesday",
    "Wednesday",
    "Thursday",
    "Friday",
    "Saturday",
    "Sunday",
  ],
};

// Usage
const { t } = useTranslation();
const weekday = t("weekdays.0"); // 'Monday'
```

### 3. **Context-based Translations**

```typescript
// Translation file
export default {
  button: "Submit",
  button_male: "Submit (Male)",
  button_female: "Submit (Female)",
};

// Usage
const { t } = useTranslation();
const gender = "female";
<Button>{t("button", { context: gender })}</Button>;
```

### 4. **Date and Number Formatting**

```tsx
import { format } from "date-fns";
import { enUS, es } from "date-fns/locale";

const FormattedDate = ({ date }: { date: Date }) => {
  const { i18n } = useTranslation();
  const locale = i18n.language === "es" ? es : enUS;

  return <Text>{format(date, "PPP", { locale })}</Text>;
};

// For numbers
const FormattedCurrency = ({ amount }: { amount: number }) => {
  const { i18n } = useTranslation();

  const formatter = new Intl.NumberFormat(i18n.language, {
    style: "currency",
    currency: "USD",
  });

  return <Text>{formatter.format(amount)}</Text>;
};
```

## Best Practices

### 1. **Key Naming Conventions**

- Use camelCase for keys: `firstName`, `lastName`
- Use dot notation for nesting: `user.profile.name`
- Use descriptive names: `errorInvalidEmail` instead of `error1`
- Group related translations: `forms.validation.required`

### 2. **Translation Organization**

```typescript
// ✅ Good: Organized by feature/context
export default {
  authentication: {
    login: "Log In",
    logout: "Log Out",
    forgotPassword: "Forgot Password",
  },
  transactions: {
    add: "Add Transaction",
    edit: "Edit Transaction",
    delete: "Delete Transaction",
  },
};

// ❌ Avoid: Flat structure for large apps
export default {
  login: "Log In",
  logout: "Log Out",
  addTransaction: "Add Transaction",
  editTransaction: "Edit Transaction",
};
```

### 3. **Handling Missing Translations**

```typescript
// i18n configuration with fallbacks
i18n.init({
  // ...
  fallbackLng: "en",
  debug: __DEV__, // Enable debug in development
  missingKeyHandler: (lng, ns, key) => {
    console.warn(`Missing translation: ${lng}.${ns}.${key}`);
  },
});
```

### 4. **Performance Optimization**

```tsx
// Use React.memo for components with translations
const TranslatedComponent = React.memo(({ data }) => {
  const { t } = useTranslation();

  return <Text>{t("common.title")}</Text>;
});

// Extract translation keys to avoid re-renders
const TRANSLATION_KEYS = {
  TITLE: "screens.home.title",
  SUBTITLE: "screens.home.subtitle",
} as const;

const OptimizedComponent = () => {
  const { t } = useTranslation();

  return (
    <View>
      <Text>{t(TRANSLATION_KEYS.TITLE)}</Text>
      <Text>{t(TRANSLATION_KEYS.SUBTITLE)}</Text>
    </View>
  );
};
```

### 5. **Testing Translations**

```tsx
// Mock i18next in tests
import { render } from "@testing-library/react-native";
import { I18nextProvider } from "react-i18next";
import i18n from "i18next";

const mockI18n = i18n.createInstance({
  lng: "en",
  resources: {
    en: { translation: { "common.save": "Save" } },
  },
});

const renderWithI18n = (component) => {
  return render(<I18nextProvider i18n={mockI18n}>{component}</I18nextProvider>);
};
```

## Translation Workflow

### 1. **Development Process**

1. **Identify Text**: Mark all user-facing text for translation
2. **Create Keys**: Define logical, hierarchical translation keys
3. **Default Language**: Write translations in the default language (English)
4. **Test**: Verify all translations render correctly
5. **Translate**: Add additional languages
6. **Review**: Have native speakers review translations

### 2. **Maintenance**

- **Regular Audits**: Check for unused translation keys
- **Missing Key Detection**: Monitor for missing translations
- **Update Process**: Maintain consistency when updating text
- **Version Control**: Track translation changes in git

### 3. **Tools and Automation**

- **Translation Management**: Consider tools like Lokalise, Crowdin, or Weblate
- **Extraction Scripts**: Automate key extraction from source code
- **Validation**: Implement checks for missing or unused keys
- **CI/CD Integration**: Automate translation updates in build process

This internationalization setup provides a solid foundation for building multilingual React Native applications with proper maintainability and scalability.
