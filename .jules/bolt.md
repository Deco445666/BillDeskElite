## 2024-05-22 - Inline Functions in Render Loop
**Learning:** Inline functions in `renderItem` props (like `onPress`) break `React.memo` optimizations for child components because a new function reference is created on every render.
**Action:** Extract handler logic to `useCallback` or stable functions before passing to memoized components.
