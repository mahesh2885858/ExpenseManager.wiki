# State Management Guide

## Overview

ExpenseManager uses **Zustand** for state management, providing a lightweight, performant, and developer-friendly approach to managing application state. The app implements persistent state storage using MMKV for fast, synchronous data operations.

## Zustand Architecture

### 1. **Store Structure Pattern**

```typescript
// Generic store pattern
type StoreState = {
  // State properties
  data: DataType[];
  loading: boolean;
  error: string | null;
};

type StoreActions = {
  // Action methods
  setData: (data: DataType[]) => void;
  setLoading: (loading: boolean) => void;
  setError: (error: string | null) => void;
  reset: () => void;
};

// Combined store type
type Store = StoreState & StoreActions;
```

## Storage Configuration

### 1. **MMKV Setup**

```typescript
// src/storage.ts
import { StateStorage } from "zustand/middleware";
import { MMKV } from "react-native-mmkv";

const storage = new MMKV({ id: "appStorage" });

const zustandStorage: () => StateStorage = () => ({
  setItem: (name, value) => {
    return storage.set(name, value);
  },
  getItem: (name) => {
    const value = storage.getString(name);
    return value ?? null;
  },
  removeItem: (name) => {
    return storage.delete(name);
  },
});

export default zustandStorage;
```

### 2. **Benefits of MMKV**

- **Performance**: Synchronous operations, no async/await needed
- **Efficiency**: Native implementation, faster than AsyncStorage
- **Reliability**: Crash-safe, atomic operations
- **Memory**: Lower memory footprint

## Account Store Implementation

### 1. **Store Definition**

```typescript
// src/stores/accountsStore.ts
import { create } from "zustand";
import { createJSONStorage, persist } from "zustand/middleware";
import zustandStorage from "../storage";
import { TAccount } from "../types";

type TAccountsState = {
  isInitialSetupDone: boolean;
  accounts: TAccount[];
};

type TAccountsStoreActions = {
  setIsInitialSetupDone: (isInitialSetupDone: boolean) => void;
  addAccount: (account: TAccount) => void;
  deleteAllAccounts: () => void;
  getSelectedAccount: () => TAccount;
  selectAccount: (id: string) => void;
};

type PositionStore = TAccountsState & TAccountsStoreActions;
```

### 2. **Store Implementation**

```typescript
const useAccountStore = create<PositionStore>()(
  persist(
    (set, get) => ({
      // Initial state
      isInitialSetupDone: false,
      accounts: [],

      // Actions
      setIsInitialSetupDone: (isInitialSetupDone: boolean) =>
        set({ isInitialSetupDone }),

      addAccount: (account: TAccount) =>
        set((state) => ({ accounts: [...state.accounts, account] })),

      deleteAllAccounts: () => set({ accounts: [] }),

      getSelectedAccount: () => get().accounts.filter((a) => a.isSelected)[0],

      selectAccount: (id) => {
        const newAccounts: TAccount[] = get().accounts.map((acc) => {
          if (acc.id === id) return { ...acc, isSelected: true };
          else return { ...acc, isSelected: false };
        });
        set({ accounts: newAccounts });
      },
    }),
    {
      name: "account-storage",
      storage: createJSONStorage(zustandStorage),
    }
  )
);

export default useAccountStore;
```

### 3. **Usage in Components**

```tsx
import useAccountStore from "../stores/accountsStore";

const MyComponent = () => {
  // Select entire store
  const accountStore = useAccountStore();

  // Select specific state (recommended for performance)
  const accounts = useAccountStore((state) => state.accounts);
  const isSetupDone = useAccountStore((state) => state.isInitialSetupDone);

  // Select actions
  const addAccount = useAccountStore((state) => state.addAccount);
  const selectAccount = useAccountStore((state) => state.selectAccount);

  // Use derived state
  const selectedAccount = useAccountStore((state) =>
    state.getSelectedAccount()
  );

  const handleAddAccount = () => {
    const newAccount = {
      id: uuid(),
      name: "New Account",
      balance: 0,
      isSelected: false,
    };
    addAccount(newAccount);
  };

  return (
    <View>
      <Text>Setup Done: {isSetupDone.toString()}</Text>
      <Text>Accounts: {accounts.length}</Text>
      <Button onPress={handleAddAccount}>Add Account</Button>
    </View>
  );
};
```

### 1. **Selective Subscriptions**

```tsx
// ❌ Avoid: Subscribing to entire store
const MyComponent = () => {
  const store = useAccountStore(); // Re-renders on any state change
  return <Text>{store.accounts.length}</Text>;
};

// ✅ Better: Selective subscription
const MyComponent = () => {
  const accountCount = useAccountStore((state) => state.accounts.length);
  return <Text>{accountCount}</Text>;
};
```

## Best Practices

### 1. **Store Organization**

- **Single Responsibility**: Each store manages one domain
- **Clear Naming**: Use descriptive names for actions and state
- **Type Safety**: Always use TypeScript interfaces
- **Persistence**: Only persist necessary state

### 2. **Action Design**

- **Immutability**: Always return new state objects
- **Atomic Operations**: Keep actions focused and atomic
- **Error Handling**: Handle errors appropriately in actions
- **Side Effects**: Minimize side effects in store actions

### 3. **Component Integration**

- **Selective Subscriptions**: Subscribe to specific state slices
- **Custom Hooks**: Create domain-specific hooks for complex selectors
- **Memoization**: Use selectors with useMemo for expensive computations
- **Cleanup**: Unsubscribe from stores when components unmount
