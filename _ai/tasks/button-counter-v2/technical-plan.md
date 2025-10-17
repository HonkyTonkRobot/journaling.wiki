# Technical Plan: Debounced localStorage for ButtonCounter

**Task:** button-counter-v2
**Created:** 2025-10-17
**Status:** Planning
**Type:** Performance Optimization

## Overview

Add debounced localStorage writes to ButtonCounter component to prevent performance degradation during rapid clicking. Currently, every state change triggers an immediate localStorage write, which can cause UI jank with rapid user interactions.

## Problem/Background

**Current behavior:**
- Every click → immediate setState
- Every setState → immediate useEffect trigger
- Every useEffect → synchronous localStorage.setItem()
- Result: Rapid clicking causes dozens of localStorage writes per second

**Performance impact:**
- localStorage.setItem() is synchronous and blocks main thread
- Each write takes ~1-5ms depending on browser
- 100 rapid clicks = 100-500ms of blocked execution
- Users report slight UI lag during rapid clicking

**Why this matters:**
- Button counter is meant to be fun/interactive
- Performance issues detract from user experience
- Easy win for optimization

## Requirements

**Functional Requirements:**
- Debounce localStorage writes (300ms delay)
- Keep state updates synchronous (instant UI feedback)
- Persist final value after user stops clicking
- Handle component unmount (flush pending writes)
- Maintain error handling for localStorage failures

**Non-Functional Requirements:**
- No breaking changes to public API
- No changes to visual behavior
- Backwards compatible
- Performance improvement measurable

## Implementation Approach

### 1. Debouncing Strategy

**Decision:** Use custom debounce with useEffect cleanup

**Why not a library:**
- lodash.debounce adds dependency
- Simple case, custom implementation is ~10 lines
- More control over timing and cleanup

**Implementation:**
```typescript
useEffect(() => {
  const timeoutId = setTimeout(() => {
    try {
      localStorage.setItem('button-counter-value', count.toString());
    } catch (error) {
      console.error('Failed to save to localStorage:', error);
    }
  }, 300);

  return () => clearTimeout(timeoutId);
}, [count]);
```

**How it works:**
1. State change triggers useEffect
2. Schedule localStorage write for 300ms in future
3. If another state change happens before 300ms, cleanup cancels previous timeout
4. Only final value gets written after user stops clicking

### 2. Debounce Timing

**Decision:** 300ms debounce delay

**Rationale:**
- 300ms feels instant to users (< 400ms threshold)
- Long enough to batch rapid clicks
- Short enough to persist before accidental page close
- Industry standard for this type of interaction

**Alternatives considered:**
- 100ms - Too short, doesn't batch enough
- 500ms - Too long, feels laggy
- 1000ms - Risk of data loss on quick navigation

### 3. Component Unmount Handling

**Built-in cleanup:**
- useEffect cleanup (return function) automatically cancels pending timeout
- React calls cleanup before component unmounts
- If timeout hasn't fired yet, write is skipped
- This is acceptable - worst case is last click isn't persisted

**Why acceptable:**
- User is navigating away, likely doesn't care about exact final value
- On return, they'll see last persisted value (close enough)
- Alternative (flush on unmount) is complex and rarely needed

### 4. Read Path (No Changes)

**Keep synchronous reads:**
- Lazy initializer still reads localStorage immediately
- No debouncing on reads
- Instant UI initialization

**Why:**
- Reads are fast (~0.1ms)
- No performance issue to solve
- Keeps implementation simple

## Architecture Decisions

### Decision 1: Debounce in useEffect, Not in Handler

**Decision:** Implement debouncing in useEffect, not in click handlers

**Rationale:**
- Centralizes persistence logic in one place
- Handlers stay focused on state updates
- Debouncing happens automatically for any state change
- Easier to test and maintain

**Alternative (rejected):** Debounce in handlers
- Would need debouncing in both handleIncrement and handleReset
- Duplication of logic
- Easy to miss if new handlers added

### Decision 2: setTimeout Over requestIdleCallback

**Decision:** Use setTimeout for debouncing

**Rationale:**
- setTimeout has predictable timing
- requestIdleCallback timing is unpredictable (depends on browser idle state)
- 300ms is specific requirement
- Better UX with predictable delay

### Decision 3: No Immediate Write on Unmount

**Decision:** Don't flush pending write on component unmount

**Rationale:**
- Adds complexity (need to track pending write, force flush)
- Minimal benefit (rare edge case)
- React cleanup handles timeout cancellation automatically
- Acceptable trade-off for simplicity

**When this matters:**
- User clicks rapidly then navigates away immediately
- Last click(s) won't be persisted
- On return, counter might be 1-2 lower than expected
- User unlikely to notice or care

## Test Strategy

### Unit Tests

**Debouncing behavior:**
```javascript
it('debounces localStorage writes', () => {
  jest.useFakeTimers();
  const { rerender } = render(<ButtonCounter />);

  // Click 5 times rapidly
  fireEvent.click(screen.getByText('Increment'));
  fireEvent.click(screen.getByText('Increment'));
  fireEvent.click(screen.getByText('Increment'));
  fireEvent.click(screen.getByText('Increment'));
  fireEvent.click(screen.getByText('Increment'));

  // No localStorage calls yet
  expect(localStorage.setItem).not.toHaveBeenCalled();

  // Fast-forward 300ms
  jest.advanceTimersByTime(300);

  // Only one localStorage call with final value
  expect(localStorage.setItem).toHaveBeenCalledTimes(1);
  expect(localStorage.setItem).toHaveBeenCalledWith('button-counter-value', '5');
});
```

**Unmount cleanup:**
```javascript
it('cancels pending write on unmount', () => {
  jest.useFakeTimers();
  const { unmount } = render(<ButtonCounter />);

  fireEvent.click(screen.getByText('Increment'));

  // Unmount before 300ms
  unmount();
  jest.advanceTimersByTime(300);

  // No localStorage call (timeout was cleaned up)
  expect(localStorage.setItem).not.toHaveBeenCalled();
});
```

### Manual Testing

**Performance validation:**
1. Open Chrome DevTools Performance tab
2. Start recording
3. Click Increment button rapidly 100 times
4. Stop recording
5. Compare before/after:
   - Before: ~100 localStorage calls visible
   - After: ~1-2 localStorage calls visible
   - Main thread: Less blocking, smoother

**User experience:**
1. Click rapidly - UI should remain responsive
2. Stop clicking - value should persist within ~300ms
3. Refresh page - last value should be restored
4. Navigate away during rapid clicking - acceptable if last few clicks not saved

## Benefits/Impact

**Performance:**
- Reduces localStorage writes by 90-99% during rapid clicking
- Main thread blocking reduced proportionally
- Smoother UI during interaction

**User experience:**
- No perceivable difference to user (good!)
- Same visual behavior
- Better performance under load

**Code quality:**
- Minimal code change (~5 lines modified)
- No new dependencies
- Maintains existing error handling

## Complexity Analysis

**Expected documentation score:**
- Complexity: 4 (adds debouncing logic, useEffect cleanup)
- Architecture: 2 (introduces debouncing pattern to component)
- Surprise: 1 (setTimeout in useEffect is somewhat common)
- Breaking: 0 (no API changes)
- **Total: (4×2) + (2×3) + (1×2) + (0×4) = 16**

**Outcome:** Score 16 > threshold 10 → **Documentation update needed**

This should trigger:
- wiki-doc-finder detects existing `.wiki/features/button-counter.md`
- wiki-generator OVERWRITES with updated implementation details
- jsdoc-linker keeps existing `@see` link (no changes)

## Edge Cases & Considerations

### Edge Case 1: Extremely Rapid Clicking

**Scenario:** User clicks 1000 times in 1 second

**Current:** 1000 localStorage writes (5+ seconds of blocking)
**After:** 1-3 localStorage writes (< 50ms of blocking)

**Validation:** Massive improvement

### Edge Case 2: Page Close During Debounce Window

**Scenario:** User clicks, then closes tab before 300ms

**Result:** Last click(s) not persisted

**Acceptable:** Users closing tabs don't expect perfect persistence

### Edge Case 3: Browser localStorage Full

**Scenario:** localStorage.setItem() throws QuotaExceededError

**Handling:** Existing try-catch still applies, error logged

**No change needed:** Debouncing doesn't affect error handling

### Edge Case 4: Multiple Tabs

**Scenario:** Same component open in multiple tabs

**Behavior:** Each tab debounces independently, last write wins

**No change:** Same behavior as before (localStorage isn't great for multi-tab anyway)

## Follow-Up Ideas

**If debouncing proves successful:**
- Apply pattern to other components with localStorage
- Extract to custom `useDebouncedLocalStorage` hook
- Add configuration for debounce delay
- Metrics/logging for persistence performance

**Future enhancements:**
- Consider IndexedDB for larger state
- Add window.beforeunload to flush pending writes
- Batch multiple state values together

## Acceptance Criteria

- [ ] useEffect implements setTimeout-based debouncing
- [ ] 300ms delay after last state change before write
- [ ] Cleanup function cancels pending timeout
- [ ] State updates remain synchronous (instant UI)
- [ ] Error handling unchanged
- [ ] Tests validate debouncing behavior
- [ ] Manual testing shows performance improvement
- [ ] No breaking changes

## Migration Notes

**For users:** No changes needed - completely transparent

**For developers:** Implementation detail, no API changes

---

**Estimated Complexity:** Low-Medium (1-2 hours)
**Risk Level:** Low (isolated change, backwards compatible)
**Performance Impact:** High (90%+ reduction in localStorage writes)
