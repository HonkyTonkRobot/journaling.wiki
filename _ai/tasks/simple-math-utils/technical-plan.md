# Technical Plan: Simple Math Utilities

**Task:** simple-math-utils
**Created:** 2025-10-17
**Status:** Planning

## Overview

Create a simple JavaScript module containing four basic arithmetic operations: add, subtract, multiply, and divide. All functions will be in a single file for simplicity.

## Problem/Background

Need basic math utility functions for the project. This serves as:
1. A foundational utility module
2. A test case for the `/document` orchestrator workflow
3. Example of simple, well-tested utility code

## Requirements

**Functional Requirements:**
- Add two numbers
- Subtract two numbers
- Multiply two numbers
- Divide two numbers (with zero-division handling)

**Non-Functional Requirements:**
- Single file implementation
- Pure functions (no side effects)
- Comprehensive error handling
- Well-tested (100% coverage target)

## Implementation Approach

### 1. File Structure

**File:** `src/utils/math.js`

Single file containing all four operations as exported functions.

### 2. Function Signatures

```javascript
/**
 * Adds two numbers
 */
export function add(a, b) { ... }

/**
 * Subtracts b from a
 */
export function subtract(a, b) { ... }

/**
 * Multiplies two numbers
 */
export function multiply(a, b) { ... }

/**
 * Divides a by b
 * @throws {Error} If b is zero
 */
export function divide(a, b) { ... }
```

### 3. Error Handling Strategy

**Division by zero:**
- Throw descriptive error: `"Cannot divide by zero"`
- Rationale: Explicit error better than returning `Infinity` or `NaN`

**Invalid inputs:**
- JavaScript will coerce types naturally
- Document expected behavior in tests
- Could add validation if needed later

### 4. Design Decisions

**Decision:** Use plain JavaScript (not TypeScript)
**Rationale:**
- Keeping it simple for demonstration
- No type definitions needed for basic math
- Easier to test quickly

**Decision:** Throw error on divide by zero
**Rationale:**
- Makes error explicit and catchable
- Better than silent `Infinity` return
- Standard practice in many languages

**Decision:** Export named functions (not default)
**Rationale:**
- Better for tree-shaking
- Clearer imports: `import { add, multiply } from './math'`
- Can import only needed functions

## Test Strategy

### Test Coverage

**Target:** 100% coverage (achievable for simple utilities)

**Test Cases:**

**add():**
- Positive numbers: `add(2, 3) === 5`
- Negative numbers: `add(-2, -3) === -5`
- Mixed signs: `add(5, -3) === 2`
- Decimals: `add(0.1, 0.2) === 0.3` (watch for floating point)
- Zero: `add(0, 5) === 5`

**subtract():**
- Positive result: `subtract(5, 3) === 2`
- Negative result: `subtract(3, 5) === -2`
- With negatives: `subtract(-5, -3) === -2`
- Zero: `subtract(5, 5) === 0`

**multiply():**
- Positive numbers: `multiply(3, 4) === 12`
- With zero: `multiply(5, 0) === 0`
- With negative: `multiply(-3, 4) === -12`
- Two negatives: `multiply(-3, -4) === 12`

**divide():**
- Basic division: `divide(10, 2) === 5`
- With decimal result: `divide(10, 3) === 3.333...`
- Negative numbers: `divide(-10, 2) === -5`
- **Error case:** `divide(10, 0)` throws error
- Edge: `divide(0, 5) === 0`

### Testing Framework

Use existing project test setup (likely Jest or similar).

**Test file:** `src/utils/math.test.js` or `src/utils/math.spec.js`

### TDD Approach

1. Write failing tests for all four functions
2. Implement minimal code to pass each test
3. Refactor if needed (unlikely for simple functions)

## Benefits/Impact

**Immediate:**
- Basic math utilities available for project
- Clean, tested utility module

**Testing `/document` workflow:**
- Simple feature to validate orchestrator
- Will generate minimal AI documentation
- Should result in minimal or no wiki documentation (functions are self-explanatory)
- Test case for "simple code that doesn't need docs" scenario

**Expected documentation score:**
- Complexity: 1-2 (very simple functions)
- Architecture: 0 (no architectural significance)
- Surprise: 0 (completely standard)
- Breaking: 0 (new file)
- **Total score: ~2-4** (well below threshold of 10)
- **Outcome:** No documentation needed (validates threshold logic)

## Edge Cases & Considerations

**Floating point precision:**
- JavaScript's `0.1 + 0.2 !== 0.3` issue
- Document in tests but don't fix (standard JS behavior)
- Could address later if needed for precision-critical operations

**Type coercion:**
- `add("5", "3")` will concatenate to `"53"`
- Document behavior but don't prevent (JavaScript convention)
- Add validation later if strict typing needed

**Infinity and NaN:**
- Large number multiplication could overflow to `Infinity`
- Division by zero explicitly throws instead of returning `Infinity`
- Document these behaviors

## Follow-Up Ideas

**If this becomes a real utility module:**
- Add TypeScript definitions
- Add input validation (strict number checking)
- Add rounding utilities
- Add precision handling for financial calculations
- Add more operations (power, modulo, etc.)

**For `/document` testing:**
- After this simple feature, try a complex feature
- Compare documentation outcomes
- Validate decision matrix on both extremes

## Acceptance Criteria

- [ ] File `src/utils/math.js` created
- [ ] Four functions implemented: add, subtract, multiply, divide
- [ ] All functions have tests
- [ ] Divide by zero throws error with clear message
- [ ] 100% test coverage achieved
- [ ] All tests pass
- [ ] Code is clean and readable
- [ ] Can run `/document` on this task folder

---

**Estimated Complexity:** Low (1-2 hours)
**Risk Level:** Minimal
**Dependencies:** None
