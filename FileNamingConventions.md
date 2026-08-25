# File Naming Conventions

## Purpose

This document defines the standard file naming conventions for the project.

The goals of these conventions are to make the codebase:

- Predictable
- Consistent
- Easy to search
- Self-descriptive
- Easy for new contributors to navigate

When naming a file, its name should clearly communicate its **primary responsibility**.

---

## 1. General Naming Rules

### 1.1 React Components

Use **PascalCase** for React component files.

```text
CreateTransaction.tsx
TransactionDetails.tsx
CategorySelector.tsx
BudgetList.tsx
```

### 1.2 Non-Component Files

Use **camelCase** for non-component files.

Examples:

```text
useTransactions.ts
formatAmount.ts
dataHelpers.ts
budgetStore.ts
transactions.repo.ts
```

This includes:

- Hooks
- Utilities
- Helpers
- Stores
- Repositories
- Configuration modules

---

### General Principle

> Avoid words that do not add meaningful information to the file's responsibility.

Examples of generally unnecessary words:

```text
Render
Component
New
```

---

# 3. Creating Entities

Use the `Create` prefix for components, screens, hooks, or actions whose primary responsibility is creating a new domain entity.

Examples:

```text
CreateTransaction.tsx
CreateCategory.tsx
CreateBudget.tsx
CreateWallet.tsx
CreateProfile.tsx
```

## 3.2 Do Not Use `Add` as an Alternative to `Create`

The project standard should use `Create` consistently when a new domain entity is being introduced.

Avoid having both:

```text
AddTransaction.tsx
CreateTransaction.tsx
```

for the same type of functionality.

Use:

```text
CreateTransaction.tsx
```

Similarly:

```text
CreateCategory.tsx
CreateBudget.tsx
CreateWallet.tsx
CreateProfile.tsx
```

---

# 4. Editing Entities

Use the `Edit` prefix when a component or screen is specifically responsible for modifying an existing entity.

Examples:

```text
EditTransaction.tsx
EditCategory.tsx
EditBudget.tsx
EditWallet.tsx
EditProfile.tsx
```

---

# 5. Components Supporting Both Creation and Editing

When the same component or screen supports both creating and editing an entity, use:

```text
CreateOrEdit<Entity>.tsx
```

Examples:

```text
CreateOrEditTransaction.tsx
CreateOrEditCategory.tsx
CreateOrEditBudget.tsx
```

---

# 6. Forms

Use the `Form` suffix for reusable components responsible primarily for collecting and managing form input.

Examples:

```text
TransactionForm.tsx
CategoryForm.tsx
BudgetForm.tsx
WalletForm.tsx
```

A form should not necessarily decide whether the operation is creating or editing.

For example:

```text
CreateTransaction.tsx
EditTransaction.tsx
TransactionForm.tsx
```

Both creation and editing flows may reuse:

```text
TransactionForm.tsx
```

### Rule

> Use `Create`, `Edit`, or `CreateOrEdit` for the feature or flow. Use `Form` for a reusable form component.

---

# 7. Displaying Entity Details

Use the `Details` suffix for components or screens responsible for displaying detailed information about an entity.

Examples:

```text
TransactionDetails.tsx
BudgetDetails.tsx
WalletDetails.tsx
ProfileDetails.tsx
```

Standard pattern:

```text
<Entity>Details.tsx
```

---

# 8. Lists

Use the `List` suffix for components responsible for rendering a collection of entities.

Examples:

```text
TransactionList.tsx
BudgetList.tsx
CategoryList.tsx
WalletList.tsx
```

Standard pattern:

```text
<Entity>List.tsx
```

Avoid:

```text
RenderTransactionList.tsx
RenderBudgetsList.tsx
TransactionsRenderer.tsx
```

Prefer:

```text
TransactionList.tsx
BudgetList.tsx
```

---

# 9. Individual List Items

Use the `Item` suffix when a component represents an individual item within a collection.

Examples:

```text
TransactionItem.tsx
BudgetItem.tsx
CategoryItem.tsx
WalletItem.tsx
```

A common structure is:

```text
TransactionList.tsx
TransactionItem.tsx
```

Where:

- `TransactionList` manages rendering the collection.
- `TransactionItem` represents one transaction.

---

# 10. Selection Components

Use the `Selector` suffix for reusable components that allow users to select an entity or value.

Examples:

```text
CategorySelector.tsx
WalletSelector.tsx
CurrencySelector.tsx
CategoryIconSelector.tsx
```

Standard pattern:

```text
<Entity>Selector.tsx
```

---

# 11. Modals

Use the `Modal` suffix for components displayed as modals.

Examples:

```text
CategorySelectionModal.tsx
CurrencySelectionModal.tsx
WalletSelectionModal.tsx
CreateProfileModal.tsx
```

Standard pattern:

```text
<Purpose>Modal.tsx
```

Examples:

```text
ConfirmDeleteModal.tsx
CategorySelectionModal.tsx
CurrencySelectionModal.tsx
```

Avoid inconsistent alternatives such as:

```text
CategoryPopup.tsx
CategoryDialog.tsx
CategoryOverlay.tsx
```

unless those components are technically or functionally different from a modal.

---

# 12. Empty States

Use the `Empty` prefix for components responsible for displaying an empty state.

Examples:

```text
EmptyTransactions.tsx
EmptyBudgets.tsx
EmptyWallets.tsx
EmptyCategories.tsx
```

Avoid:

```text
EmptyTransactionsComponent.tsx
EmptyBudgetComponent.tsx
```

The word `Component` should not be added unless it provides meaningful distinction.

---

# 13. Utility Files

Utility files should use **camelCase** and describe the operation they perform.

Examples:

```text
formatAmount.ts
getDateFilterText.ts
validateImportedData.ts
getUniqueData.ts
```

Preferred naming patterns:

```text
format<Entity>.ts
get<Entity>.ts
validate<Entity>.ts
calculate<Entity>.ts
parse<Entity>.ts
```

Examples:

```text
formatAmount.ts
formatDate.ts
calculateBudgetTotal.ts
validateTransaction.ts
getBudgetPeriodRange.ts
```

Use the most specific name possible.

---

# 14. Repository Files

Repository files should follow this pattern:

```text
<entities>.repo.ts
```

Examples:

```text
budgets.repo.ts
categories.repo.ts
profiles.repo.ts
transactions.repo.ts
wallets.repo.ts
```

Repository names should normally be plural because they manage persistence operations for a collection of entities.

---

# 15. Store Files

Store files should use **camelCase** and follow a consistent naming pattern.

Recommended pattern:

```text
<entities>Store.ts
```

Examples:

```text
transactionsStore.ts
categoriesStore.ts
budgetsStore.ts
walletsStore.ts
profilesStore.ts
```

For application-wide concepts:

```text
settingsStore.ts
uiStore.ts
```

### Consistency Rule

Use plural names when the store manages a collection or domain containing multiple entities.

For example:

```text
transactionsStore.ts
categoriesStore.ts
budgetsStore.ts
walletsStore.ts
profilesStore.ts
```

Avoid mixing singular and plural naming without a meaningful reason.

---

# 22. Type Files

Type definition files should use **camelCase/lowercase domain names** and the `.d.ts` extension.

Recommended structure:

```text
budget.d.ts
transaction.d.ts
wallet.d.ts
category.d.ts
profile.d.ts
```

A type file may contain multiple interfaces or types belonging to the same domain.

For example:

```text
transaction.d.ts
```

may contain:

```text
Transaction
TransactionType
TransactionFilters
TransactionSort
```

The filename should represent the domain rather than every individual type contained inside it.

---
