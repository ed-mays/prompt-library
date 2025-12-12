# Boy Scout Instructions: Clean Code Guidelines

These instructions summarize the "Clean Code" refactoring patterns expected of your code. Use these guidelines to proactively improve code quality during development tasks.

## 1. Extract Semantic Predicates
**Pattern**: Raw boolean comparisons in logical flows.
**Refactoring**: Extract meaningful boolean checks into named private helper methods.

- **Before**: `if (user.role === 'ADMIN' && user.active) ...`
- **After**: `if (this.canDeleteUsers(user)) ...`
- **Why**: Reduces cognitive load. The code reads like English rules rather than implementation details.

## 2. Flatten Logic & Positive Naming
**Pattern**: Deeply nested `if/else` blocks or double-negative method names (e.g., `isInvalid`).
**Refactoring**: 
- Rename methods to positive assertions (e.g., `isValid`).
- Use **Guard Clauses** to handle edge cases early and return/throw, keeping the "happy path" flat.

- **Before**: 
  ```typescript
  if (!isInvalid) {
    if (condition) {
       // logic
    }
  }
  ```
- **After**:
  ```typescript
  if (isInvalid) return;
  if (!condition) return;
  // logic
  ```

## 3. Encapsulate Complex Navigation/Logic
**Pattern**: Repeating the *mechanics* of how to walk through data (e.g., parsing a string, moving pointers).
**Refactoring**: Extract the traversal mechanism into a helper method.

- **Context**: A parser that needs to skip different amounts of characters based on content.
- **Action**: Create `advanceCursor(current, step)` helper.
- **Why**: Centralizes structural rules. If the rules of "movement" change, they change in one place.

## 4. Eliminate Magic Numbers & Strings
**Pattern**: Raw numbers (literals) or repeated error string literals scattered in code.
**Refactoring**: Define `private static readonly` constants or enums.

- **Before**: `if (status === 404) ...`
- **After**: `if (status === HttpStatus.NOT_FOUND) ...`
- **Why**: Disambiguates numbers (what does `404` mean?). Makes changing values trivial.

## 5. Small Functions & Single Responsibility
**Pattern**: Long functions (e.g., > 20 lines) or functions doing multiple things (indicated by "AND" in the name or logic).
**Refactoring**: Split into smaller, single-purpose functions.

- **Why**: Improves readability and testability. Small functions are easier to understand and reuse.

## 6. Reduce Parameter Lists
**Pattern**: Methods taking more than 3 arguments.
**Refactoring**: Introduce a **Parameter Object** or pass context objects.

- **Before**: `function createUser(name: string, email: string, role: string, isActive: boolean)`
- **After**: `function createUser(userConfig: UserConfig)`
- **Why**: Reduces complexity. New parameters don't break existing callers.

## 7. Replace Comments with Expressive Code
**Pattern**: Comments explaining *what* the code is doing or *why* (if because of obscurity).
**Refactoring**: Rename variables/methods to describe the intent, then delete the comment.

- **Before**: 
  ```typescript
  // check if eligble for discount
  if (order.total > 100 && !order.hasCoupon) ...
  ```
- **After**:
  ```typescript
  if (order.isEligibleForDiscount()) ...
  ```
- **Why**: Comments rot (get out of sync). Code *is* truth.

## Summary Checklist
When reading code, ask:
1. [ ] **Can I name this condition?** -> Extract Predicate.
2. [ ] **Am I squinting at indentation?** -> Flatten/Invert Logic.
3. [ ] **Did I copy-paste this loop step?** -> Extract Traversal Helper.
4. [ ] **What does this number mean?** -> Extract Constant.
5. [ ] **Is this function scrolling off screen?** -> Extract Method.
6. [ ] **Too many arguments?** -> Introduce Parameter Object.
7. [ ] **Am I reading a comment to understand the code?** -> Rename & Remove Comment.
