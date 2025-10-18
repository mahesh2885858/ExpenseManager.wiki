# State Management Guide 🏪

## Overview

ExpenseManager uses **Zustand** for state management, providing a lightweight, performant, and developer-friendly approach to managing application state. The app implements persistent state storage using MMKV for fast, synchronous data operations.

## Zustand Architecture

### 1. **Core Concepts**

Zustand follows a simple pattern:

- **State**: Plain JavaScript objects
- **Actions**: Functions that modify state
- **Selectors**: Functions to access specific state slices
- **Persistence**: Automatic state persistence with middleware

### 2. **Store Structure Pattern**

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

## Transaction Store (Example Implementation)

### 1. **Transaction Types**

```typescript
// src/types/transactions.d.ts
export type TTransaction = {
  id: string;
  accountId: string;
  amount: number;
  description: string;
  category: string;
  type: "income" | "expense";
  date: Date;
  attachments?: string[];
};

export type TTransactionFilter = {
  accountId?: string;
  category?: string;
  type?: "income" | "expense";
  dateFrom?: Date;
  dateTo?: Date;
};
```

### 2. **Transaction Store Implementation**

```typescript
// src/stores/transactionsStore.ts
import { create } from "zustand";
import { createJSONStorage, persist } from "zustand/middleware";
import zustandStorage from "../storage";
import { TTransaction, TTransactionFilter } from "../types";

type TTransactionsState = {
  transactions: TTransaction[];
  filter: TTransactionFilter;
  loading: boolean;
};

type TTransactionsActions = {
  addTransaction: (transaction: TTransaction) => void;
  updateTransaction: (id: string, updates: Partial<TTransaction>) => void;
  deleteTransaction: (id: string) => void;
  setFilter: (filter: TTransactionFilter) => void;
  clearFilter: () => void;
  getFilteredTransactions: () => TTransaction[];
  getTransactionsByAccount: (accountId: string) => TTransaction[];
  getTotalByType: (type: "income" | "expense", accountId?: string) => number;
  setLoading: (loading: boolean) => void;
};

type TransactionsStore = TTransactionsState & TTransactionsActions;

const useTransactionsStore = create<TransactionsStore>()(
  persist(
    (set, get) => ({
      // Initial state
      transactions: [],
      filter: {},
      loading: false,

      // Actions
      addTransaction: (transaction) =>
        set((state) => ({
          transactions: [...state.transactions, transaction],
        })),

      updateTransaction: (id, updates) =>
        set((state) => ({
          transactions: state.transactions.map((t) =>
            t.id === id ? { ...t, ...updates } : t
          ),
        })),

      deleteTransaction: (id) =>
        set((state) => ({
          transactions: state.transactions.filter((t) => t.id !== id),
        })),

      setFilter: (filter) => set({ filter }),

      clearFilter: () => set({ filter: {} }),

      getFilteredTransactions: () => {
        const { transactions, filter } = get();
        return transactions.filter((transaction) => {
          if (filter.accountId && transaction.accountId !== filter.accountId) {
            return false;
          }
          if (filter.type && transaction.type !== filter.type) {
            return false;
          }
          if (filter.category && transaction.category !== filter.category) {
            return false;
          }
          if (filter.dateFrom && transaction.date < filter.dateFrom) {
            return false;
          }
          if (filter.dateTo && transaction.date > filter.dateTo) {
            return false;
          }
          return true;
        });
      },

      getTransactionsByAccount: (accountId) =>
        get().transactions.filter((t) => t.accountId === accountId),

      getTotalByType: (type, accountId) => {
        const transactions = accountId
          ? get().getTransactionsByAccount(accountId)
          : get().transactions;

        return transactions
          .filter((t) => t.type === type)
          .reduce((sum, t) => sum + t.amount, 0);
      },

      setLoading: (loading) => set({ loading }),
    }),
    {
      name: "transactions-storage",
      storage: createJSONStorage(zustandStorage),
    }
  )
);

export default useTransactionsStore;
```

## Advanced Patterns

### 1. **Computed Properties with Selectors**

```tsx
// Custom hook for derived state
const useAccountSummary = () => {
  return useAccountStore((state) => {
    const selectedAccount = state.getSelectedAccount();
    const totalAccounts = state.accounts.length;
    const totalBalance = state.accounts.reduce(
      (sum, acc) => sum + acc.balance,
      0
    );

    return {
      selectedAccount,
      totalAccounts,
      totalBalance,
      hasMultipleAccounts: totalAccounts > 1,
    };
  });
};

// Usage in component
const Dashboard = () => {
  const { selectedAccount, totalBalance, hasMultipleAccounts } =
    useAccountSummary();

  return (
    <View>
      <Text>Total Balance: ${totalBalance}</Text>
      {hasMultipleAccounts && <Text>Selected: {selectedAccount?.name}</Text>}
    </View>
  );
};
```

### 2. **Middleware and Subscriptions**

```typescript
// Logger middleware for debugging
const loggerMiddleware = (config) => (set, get, api) =>
  config(
    (args) => {
      console.log("Previous state:", get());
      set(args);
      console.log("New state:", get());
    },
    get,
    api
  );

// Store with middleware
const useAccountStore = create<AccountStore>()(
  persist(
    loggerMiddleware((set, get) => ({
      // Store implementation
    })),
    { name: "account-storage", storage: createJSONStorage(zustandStorage) }
  )
);
```

### 3. **Store Subscription Outside React**

```typescript
// Subscribe to store changes outside components
const unsubscribe = useAccountStore.subscribe(
  (state) => state.accounts,
  (accounts) => {
    console.log("Accounts changed:", accounts);
    // Perform side effects
  }
);

// Cleanup subscription
unsubscribe();
```

### 4. **Immer Integration for Complex Updates**

```typescript
import { immer } from "zustand/middleware/immer";

const useComplexStore = create<ComplexStore>()(
  persist(
    immer((set, get) => ({
      complexData: { nested: { deep: { values: [] } } },

      updateNestedValue: (index, value) =>
        set((state) => {
          state.complexData.nested.deep.values[index] = value;
        }),
    })),
    { name: "complex-storage", storage: createJSONStorage(zustandStorage) }
  )
);
```

## Performance Optimization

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

### 2. **Memoized Selectors**

```typescript
import { useMemo } from "react";

const useExpensiveSelector = () => {
  return useTransactionsStore(
    useMemo(
      () => (state) => {
        // Expensive computation
        return state.transactions
          .filter((t) => t.type === "expense")
          .sort((a, b) => b.date.getTime() - a.date.getTime())
          .slice(0, 10);
      },
      []
    )
  );
};
```

### 3. **Shallow Comparison**

```typescript
import { shallow } from "zustand/shallow";

const MyComponent = () => {
  const { accounts, addAccount } = useAccountStore(
    (state) => ({ accounts: state.accounts, addAccount: state.addAccount }),
    shallow // Prevent re-render if object shape is the same
  );
};
```

## Testing Stores

### 1. **Unit Testing**

```typescript
import { renderHook, act } from "@testing-library/react-hooks";
import useAccountStore from "../accountsStore";

describe("AccountStore", () => {
  beforeEach(() => {
    useAccountStore.getState().deleteAllAccounts();
  });

  it("should add account", () => {
    const { result } = renderHook(() => useAccountStore());

    act(() => {
      result.current.addAccount({
        id: "1",
        name: "Test Account",
        balance: 1000,
        isSelected: true,
      });
    });

    expect(result.current.accounts).toHaveLength(1);
    expect(result.current.accounts[0].name).toBe("Test Account");
  });
});
```

### 2. **Mocking in Component Tests**

```typescript
import { render } from "@testing-library/react-native";
import useAccountStore from "../stores/accountsStore";

// Mock the store
jest.mock("../stores/accountsStore");

const mockAccountStore = useAccountStore as jest.MockedFunction<
  typeof useAccountStore
>;

describe("MyComponent", () => {
  it("renders correctly", () => {
    mockAccountStore.mockReturnValue({
      accounts: [{ id: "1", name: "Test", balance: 100, isSelected: true }],
      addAccount: jest.fn(),
      // ... other store methods
    });

    const { getByText } = render(<MyComponent />);
    expect(getByText("Test")).toBeTruthy();
  });
});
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

### 4. **Performance**

- **Shallow Comparison**: Use shallow comparison for object selectors
- **Batch Updates**: Group related state updates
- **Minimize Re-renders**: Use specific selectors to prevent unnecessary re-renders
- **Lazy Loading**: Load store data only when needed

This state management approach with Zustand provides a robust, performant, and maintainable solution for ExpenseManager while keeping the learning curve minimal and the code clean.
