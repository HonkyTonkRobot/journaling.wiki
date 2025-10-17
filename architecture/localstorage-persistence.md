# Architecture Pattern: localStorage Persistence in React Components

**Date:** 2025-10-17
**Status:** Established
**First Used:** [[features/button-counter]]

## Pattern

Persist React component state across browser sessions using localStorage with lazy initialization and comprehensive error handling.

## Implementation Template

```typescript
const [state, setState] = useState<T>(() => {
  try {
    const stored = localStorage.getItem(KEY);
    if (stored) {
      return JSON.parse(stored);
    }
    return defaultValue;
  } catch (error) {
    console.error('Failed to load from localStorage:', error);
    return defaultValue;
  }
});

useEffect(() => {
  try {
    localStorage.setItem(KEY, JSON.stringify(state));
  } catch (error) {
    console.error('Failed to save to localStorage:', error);
  }
}, [state]);
```

## Key Design Points

### 1. Lazy Initialization

Use `useState(() => ...)` callback form to read storage only once:
- Prevents unnecessary reads on re-renders
- Handles errors during initial mount
- Provides fallback value when storage unavailable

### 2. Error Handling

Wrap all storage operations in try-catch blocks:
- **Read errors** → Use default value, component works without persistence
- **Write errors** → Log and continue, component remains functional
- **Common failures:** Private browsing, storage full, permissions

### 3. useEffect Synchronization

Sync state to storage in `useEffect` rather than event handlers:
- Centralized persistence logic
- Captures all state changes regardless of source
- Keeps handlers focused on business logic

## When to Use

**Good fit:**
- User preferences (theme, language, settings)
- Draft/unsaved work (form data, editor content)
- UI state (expanded panels, selected tabs)
- Non-sensitive client-side data

**Poor fit:**
- Sensitive data (use encrypted backend storage)
- Large datasets > 5MB (use IndexedDB)
- Data requiring server sync (use proper state management)
- Cross-tab communication (use BroadcastChannel)

## Trade-offs

**Pros:**
- Simple, no dependencies
- Works offline
- Standards-based API
- Survives page reloads and browser restarts

**Cons:**
- Synchronous API (blocks main thread)
- Storage limits vary by browser (5-10MB typical)
- No encryption
- Not suitable for multi-tab synchronization without additional work

## Error Recovery Strategies

| Scenario | Recovery |
|----------|----------|
| Storage disabled | Fall back to memory-only state, warn user |
| Storage full | Log error, continue with current state |
| Corrupt data | Parse with default value fallback |
| Permission denied | Use default value, log warning |

## Examples in Codebase

- [[features/button-counter]] - Simple counter persistence
- Future: User preferences, draft content, UI state

## References

- [MDN: Using the Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API)
- [React Docs: Lazy Initial State](https://react.dev/reference/react/useState#avoiding-recreating-the-initial-state)

---

**Pattern established:** 2025-10-17
**Maintainer:** J
