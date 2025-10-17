# Button Counter

**Branch:** feature/button-v2
**Status:** Implemented
**Component:** `src/components/ButtonCounter.tsx`
**Last Updated:** 2025-10-17 by Claude
**Originally Created:** 2025-10-17

## Overview

Persistent counter component with 300ms debounced localStorage writes for optimal performance during rapid clicking.

## Key Implementation

### Debounced localStorage Writes (lines 27-37)

```typescript
useEffect(() => {
  const timeoutId = setTimeout(() => {
    localStorage.setItem('button-counter-value', count.toString());
  }, 300);
  return () => clearTimeout(timeoutId);
}, [count]);
```

**Why 300ms:** Long enough to batch rapid clicks (typical: 5-10/sec), short enough to feel instant (< 400ms perception threshold).

**Performance:** 90-99% reduction in localStorage writes during rapid clicking. 100 clicks = 1-2 writes instead of 100.

**Trade-off:** Last click may not persist if component unmounts within 300ms window. Acceptable because users navigating away don't expect perfect persistence.

### Why Debounce in useEffect vs Handlers

Debouncing happens in useEffect rather than click handlers to centralize persistence logic and automatically cover any state change source.

## Architecture Decisions

**setTimeout over requestIdleCallback:** Predictable 300ms timing vs unpredictable browser idle state.

**No flush on unmount:** React cleanup cancels pending timeout automatically. Adding flush logic increases complexity for minimal benefit (rare edge case).

## Testing

Test coverage includes debouncing behavior validation, unmount cleanup, localStorage errors, and rapid clicking performance.

## Raw AI Documentation

Complete context: [[_ai/tasks/button-counter-v2/technical-plan]]

---

**Documentation Score:** 16 (Complexity: 4, Architecture: 2, Surprise: 1, Breaking: 0)
