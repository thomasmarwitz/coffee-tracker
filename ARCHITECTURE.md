# Coffee Tracker Architecture Overview

## Executive Summary

The Coffee Tracker is a **zero-dependency, Vanilla JavaScript Single Page Application (SPA)**. It was built with a philosophy of "understanding the metal"—avoiding the complexity of build tools (Webpack, Vite), frameworks (React, Vue), and external libraries to create a lightweight, performant, and self-contained application that runs directly in any modern browser.

While this approach guarantees longevity (no `npm install` fatigue) and raw performance, it comes with trade-offs in Developer Experience (DevEx) typical of pre-ES6 module eras.

## Architecture Layers

The application follows a strict unidirectional data flow, similar to Flux/Redux but implemented without libraries.

```mermaid
graph TD
    UI[UI Layer (Views & Components)] -->|Actions| State[AppState (Observable)]
    State -->|CRUD| Repo[Repository Layer]
    Repo -->|Validation| Models[Data Models]
    Repo -->|Persistence| Storage[Storage Adapter]
    Storage -->|JSON| LS[(localStorage)]

    State -->|Notify| UI
    Router[Hash Router] -->|Update View| State
```

1.  **UI Layer (`js/ui/`)**: Pure functions that generate HTML strings or manipulate DOM elements.
2.  **State Layer (`js/state/`)**: Centralized observable state that bridges the UI and Data layers.
3.  **Repository Layer (`js/data/repository.js`)**: Encapsulates data access, business logic, and cascade operations.
4.  **Models Layer (`js/data/models.js`)**: Factory functions for creating entities and validating data.
5.  **Storage Layer (`js/data/storage.js`)**: A wrapper around `localStorage` handling serialization and error checking.

---

## Deep Dive: Key Patterns

### 1. Repository Pattern (`js/data/repository.js`)

Instead of accessing `localStorage` directly in views, the Repository pattern centralizes all data operations. This allows for complex logic like "Cascade Deletes" (deleting a machine also deletes its runs) to live in one place.

**Current Implementation:**
```javascript
const MachineRepository = {
  delete(id) {
    // 1. Get data
    const machines = this.getAll();
    // 2. Filter
    const filtered = machines.filter(m => m.id !== id);
    // 3. Cascade delete dependencies
    RunRepository.deleteByMachine(id);
    // 4. Persist
    Storage.set(Config.STORAGE_KEYS.MACHINES, filtered);
  }
};
```

### 2. Hash Router (`js/ui/router.js`)

A custom router that relies on `window.location.hash` (`#beans/123`). This avoids the need for server-side configuration (required for History API) and works perfectly on static hosts like GitHub Pages.

**Key Concept:**
It parses patterns like `beans/:beanId/machines/:machineId` manually:

```javascript
// js/ui/router.js
function matchPattern(pattern, path) {
  // Manual string splitting and matching
  const patternParts = pattern.split('/');
  const pathParts = path.split('/');
  // ... loop and match :params
}
```

### 3. Factory Models & Validation (`js/data/models.js`)

Instead of Classes, the project uses Factory Functions (`create`) and separate `validate` functions. This promotes data-as-data (POJOs - Plain Old JavaScript Objects) rather than rich objects with methods.

```javascript
// js/data/models.js
const MachineModel = {
  create(name, parameters) {
    return {
      id: Helpers.generateUUID(), // Encapsulated ID generation
      name: name.trim(),
      parameters: parameters,
      createdAt: Date.now()
    };
  },
  validate(machine) {
    // Explicit validation logic decoupled from creation
    const errors = [];
    if (!machine.name) errors.push('Name required');
    return errors;
  }
};
```

### 4. Observable State (`js/state/appState.js`)

A simplified Observer pattern. The "Store" holds the state, and the "View" subscribes to changes.

```javascript
// js/state/appState.js
const AppState = (function() {
  let state = { machines: [] };
  let observers = [];

  return {
    subscribe(fn) { observers.push(fn); },
    setState(updates) {
      state = { ...state, ...updates }; // Immutable update
      observers.forEach(fn => fn(state)); // Notify UI
    }
  };
})();
```

---

## Pros & Cons Analysis

### Pros
*   **Zero Dependencies**: The project will *always* work. No breaking changes in dependencies, no security vulnerabilities in `node_modules`, no build step failures.
*   **Performance**: Raw DOM manipulation (when done carefully) and lack of framework overhead results in extremely fast load times and runtime performance.
*   **"Close to the Metal"**: Developers understand exactly how the DOM, Event Loop, and Browser APIs work without abstraction layers obscuring them.

### Cons
*   **Global Namespace Pollution**: The project relies on IIFEs assigning to the global `window` object (e.g., `Repository`, `AppState`). If a third-party script used the same name, the app would break.
*   **Lack of Type Safety**: Without TypeScript or JSDoc types, refactoring is risky. Changing a property name in a Model requires a manual "Find & Replace" audit across the entire codebase.
*   **Verbosity**: Standard tasks like updating a list of items in the DOM require writing loop logic and HTML string concatenation manually, which is error-prone compared to declarative frameworks.
*   **CSS Isolation**: Without Scoped CSS or CSS-in-JS, styles can easily leak and cause side effects across different "views".

---

## Modernization & Comparisons

### vs. Modern JavaScript (ES Modules)

The current codebase uses the **Revealing Module Pattern (IIFE)**, a standard from ~2010-2015.

**Current (Legacy):**
```javascript
// global scope
const Repository = (function() {
  return { ... };
})();
```

**Modern (ES6 Modules):**
```javascript
// repository.js
export const Repository = { ... };

// main.js
import { Repository } from './data/repository.js';
```
*Impact*: Moving to ES Modules would eliminate global namespace pollution and allow for tree-shaking, though it requires a slightly more complex local dev setup (running a local server to avoid CORS issues with `file://`).

### vs. TypeScript

**Current:**
You must manually check if `machine` exists and has a `name`.
```javascript
function getMachineName(machine) {
  if (machine && machine.name) { ... }
}
```

**TypeScript:**
Interfaces define the shape, preventing entire categories of bugs at compile time.
```typescript
interface Machine {
  id: string;
  name: string;
}

function getMachineName(machine: Machine) {
  return machine.name; // Guaranteed to exist
}
```

### vs. React

**Current (Imperative/String Manipulation):**
Re-rendering often involves destroying and recreating DOM nodes using innerHTML, which loses input focus and scroll position unless carefully managed.
```javascript
container.innerHTML = machines.map(m =>
  `<div class="card">${m.name}</div>`
).join('');
```

**React (Declarative/Virtual DOM):**
React keeps the DOM in sync with state efficiently.
```jsx
return (
  <div>
    {machines.map(m => <Card key={m.id} name={m.name} />)}
  </div>
);
```

### vs. Svelte

**Svelte** is perhaps the closest "spiritual successor" to this project's architecture. Like this project, Svelte compiles away the framework, resulting in tiny bundles and direct DOM manipulation.
*   **Similarity**: Svelte stores are very similar to the `AppState` observable pattern used here.
*   **Difference**: Svelte handles the "reactivity" (updating the DOM when state changes) automatically at compile time, whereas this project manually triggers `render()` on state changes.
