<!--
SYNC IMPACT REPORT
===================
Version Change: N/A → 1.0.0
Constitution Type: Initial adoption
Principles Created:
  1. TypeScript-First Development
  2. Test-Driven Development (TDD)
  3. Cross-Platform UX Consistency
  4. Performance & Bundle Optimization
  5. Mobile-First Best Practices

Templates Status:
  ✅ plan-template.md - Validated (Constitution Check section aligns)
  ✅ spec-template.md - Validated (Requirements structure compatible)
  ✅ tasks-template.md - Validated (Testing phases align with TDD principle)

Follow-up Actions: None
Deferred Items: None
-->

# BibICar Mobile App Constitution

## Core Principles

### I. TypeScript-First Development

**Rules** (NON-NEGOTIABLE):
- All application code MUST be written in TypeScript with strict mode enabled
- No use of `any` type except in controlled scenarios with explicit justification
- All component props, function parameters, and return types MUST have explicit type annotations
- Shared types and interfaces MUST be defined in dedicated type definition files
- Type-only imports MUST use `import type` syntax to optimize bundle size

**Rationale**: TypeScript's static typing catches errors at compile-time rather than runtime, which is critical for mobile apps where runtime errors directly impact user experience and app store ratings. Strict typing enables better IDE support, refactoring safety, and serves as living documentation.

---

### II. Test-Driven Development (TDD)

**Rules** (NON-NEGOTIABLE):
- Tests MUST be written BEFORE implementation (Red-Green-Refactor cycle)
- User acceptance tests MUST be written and approved by stakeholders before development begins
- Every feature MUST include:
  - **Unit tests**: Individual component/function behavior using Jest
  - **Integration tests**: Component interaction flows
  - **E2E tests**: Critical user journeys using Detox or similar framework
- All tests MUST pass before code review
- Code coverage MUST be monitored; new code SHOULD NOT decrease overall coverage
- Tests MUST fail before implementation (verify tests are actually testing)

**Rationale**: TDD ensures requirements are clear before coding begins, prevents regression bugs, and enables confident refactoring. In mobile development, where manual testing across devices is expensive, automated tests are essential for maintaining quality at scale.

---

### III. Cross-Platform UX Consistency

**Rules** (NON-NEGOTIABLE):
- UI components MUST render consistently across both iOS and Android platforms
- Platform-specific code MUST be isolated using Expo's Platform module or platform-specific files (.ios.tsx, .android.tsx)
- Navigation patterns MUST follow platform conventions (iOS: tab navigation, Android: drawer support where appropriate)
- Spacing, typography, and colors MUST use design tokens from a centralized theme system
- Touch targets MUST meet accessibility guidelines:
  - Minimum 44x44 points (iOS)
  - Minimum 48x48 dp (Android)
- All interactive elements MUST provide visual feedback (press states, haptics where appropriate)
- Components MUST use `react-native-reanimated` for animations (60 FPS target)

**Rationale**: Users expect native platform behavior. Inconsistent UX leads to poor app store reviews, user confusion, and increased support costs. A design system ensures maintainability and brand consistency.

---

### IV. Performance & Bundle Optimization

**Rules** (NON-NEGOTIABLE):
- Images MUST use Expo's `expo-image` with appropriate optimization:
  - WebP format preferred for Android
  - Lazy loading for off-screen images
  - Appropriate resolution for device DPI
- Lists with >50 items MUST use virtualization (`FlashList` or `FlatList`)
- Heavy computations MUST be offloaded to background threads using `react-native-worklets`
- Memory leaks MUST be prevented:
  - All subscriptions/listeners cleaned up in useEffect cleanup
  - No circular references in navigation stacks
- Network requests MUST implement:
  - Response caching where appropriate
  - Request cancellation on screen unmount
  - Retry logic with exponential backoff

**Performance Targets**:
- 60 FPS for all animations and gestures
- Time to Interactive (TTI) < 5 seconds

**Rationale**: Mobile devices have limited resources. Poor performance leads to battery drain, crashes, and user abandonment. Performance metrics directly correlate with user retention and app store rankings.

---

### V. Mobile-First Best Practices

**Rules** (NON-NEGOTIABLE):
- All features MUST handle offline scenarios gracefully:
  - Show appropriate offline indicators
  - Queue mutations for retry when online
  - Cache critical data locally
- Network state changes MUST be monitored and handled (`expo-network`)
- Permissions MUST be requested with clear rationale before use
- Sensitive data MUST use `expo-secure-store` (not AsyncStorage)
- Deep links MUST be tested and properly configured (`expo-linking`)
- App state transitions MUST be handled:
  - Save state when app moves to background
  - Refresh stale data when returning to foreground
- Push notifications MUST be tested across both platforms if implemented
- Forms MUST:
  - Respect keyboard avoidance
  - Use appropriate keyboard types (email, numeric, etc.)
  - Show validation feedback inline
- Accessibility MUST be first-class:
  - All interactive elements have accessibility labels
  - Support for system text scaling

**Rationale**: Mobile apps face unique challenges (intermittent connectivity, varied screen sizes, platform-specific APIs). Following mobile-first practices prevents common pitfalls and ensures a professional, polished user experience.

---

## Development Workflow

### Code Review Requirements

- All code MUST pass ESLint with `eslint-config-expo` rules
- All TypeScript MUST compile without errors or warnings
- All tests MUST pass (unit, integration, E2E for affected areas)
- Code reviews MUST verify:
  - Type safety (no `any` abuse)
  - Performance implications (unnecessary re-renders, large bundles)
  - Accessibility compliance
  - Cross-platform testing evidence (screenshots or video from iOS + Android)

### Testing Gates

- **Unit Tests**: Run on every commit (pre-commit hook)
- **Integration Tests**: Run on PR creation/update
- **E2E Tests**: Run on critical paths before merge to main
- **Manual Testing**: Required for visual changes on both iOS and Android before PR approval

### Expo Development Workflow

- Development MUST use Expo Go or development builds
- Production builds MUST be tested via TestFlight (iOS) and Internal Testing (Android) before release
- Over-the-Air (OTA) updates via EAS Update MUST be used for JavaScript-only changes
- Native dependency changes MUST trigger new binary builds

---

## Quality Standards

### Code Organization

- Feature modules MUST follow consistent structure:
  ```
  app/[feature]/
  ├── components/     # Feature-specific components
  ├── hooks/          # Feature-specific hooks
  ├── types.ts        # Feature-specific types
  ├── utils.ts        # Feature-specific utilities
  └── _layout.tsx     # Feature routes
  ```
- Shared code MUST live in top-level directories:
  - `/components` - Reusable UI components
  - `/hooks` - Shared React hooks
  - `/utils` - Utility functions
  - `/services` - API clients, business logic
  - `/types` - Global type definitions
  - `/constants` - App-wide constants (theme, config)

### Complexity Management

- Components over 300 lines MUST be refactored into smaller components
- Files with >5 useEffect hooks indicate need for custom hook extraction
- Prop drilling >3 levels deep MUST use Context API or state management

---

## Governance

### Amendment Process

- Constitution changes require:
  1. Written proposal with rationale
  2. Review by project lead/team
  3. Update to all affected templates and documentation
  4. Version bump according to semantic versioning

### Versioning Policy

- **MAJOR**: Principle removal or backward-incompatible governance changes
- **MINOR**: New principle added or material expansion
- **PATCH**: Clarifications, wording improvements, non-semantic changes

### Compliance

- All pull requests MUST verify compliance with these principles
- Exceptions MUST be documented in PR description with:
  - Which principle is violated
  - Why it's necessary
  - Mitigation plan or timeline for compliance
- Constitution supersedes all other coding practices or preferences
- Spec templates (spec-template.md, plan-template.md, tasks-template.md) MUST align with these principles

### Living Document

This constitution evolves with the project. When mobile best practices change or new Expo capabilities emerge, this document MUST be updated to reflect current standards.

---

**Version**: 1.0.0 | **Ratified**: 2025-11-11 | **Last Amended**: 2025-11-11
