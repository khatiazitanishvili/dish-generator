# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

All commands run from the `app/` directory:

```bash
npx expo start          # start dev server (scan QR with Expo Go)
npx expo start --ios    # open in iOS Simulator
npx expo start --android
npx jest                # run all tests
npx jest --testPathPattern="geminiService"  # run a single test file
npx tsc --noEmit        # type-check without building
```

## Architecture

**Single-repo structure:** `app/` contains the Expo managed-workflow project. `designs/` holds finalized HTML mockups (reference only, not part of the build).

**State machine, no navigation library.** `App.tsx` owns a `state: AppState` union (`empty | loading | results | error`) and renders the matching screen component. There is no React Navigation — state transitions drive all screen changes. Wrap `setState` calls in `LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut)` for smooth cross-fades.

```ts
// types/index.ts (to be created)
type AppState =
  | { kind: 'empty' }
  | { kind: 'loading' }
  | { kind: 'results'; dishes: Dish[] }
  | { kind: 'error'; error: AppError };

interface Dish {
  name: string;
  description: string;
  imageUri: string;   // Pollinations URL, pre-built
}
```

**Services:**
- `src/services/geminiService.ts` — compresses the menu photo (max 1024px, JPEG 0.7), sends it to Gemini Flash as base64, returns `Dish[]`. Uses `AbortController` with a 20s timeout.
- `src/utils/pollinations.ts` — builds `https://image.pollinations.ai/prompt/...` URLs. Truncates description to 80 chars before URL-encoding.

**Error model:** `AppError` class with a `kind` discriminant (`networkError | parseFailure | noDishesFound | timeout`). All API error paths throw `AppError`; the UI pattern-matches on `kind`.

**API keys:**
- `EXPO_PUBLIC_GEMINI_KEY` in `.env` (never commit). Gemini model constant: `"gemini-2.0-flash"` defined in `src/config/geminiConfig.ts`.
- Pollinations.ai requires no key — plain URL fetch.

## Design System

Theme tokens live in `src/theme.ts`. Dark-only app — never implement light mode.

| Token | Value |
|---|---|
| `colors.background` | `#1A1A1A` |
| `colors.surface` | `#2A2A2A` |
| `colors.accent` | `#F5A623` (amber — CTAs, shimmer highlight) |
| `colors.textPrimary` | `#FFFFFF` |
| `colors.textSecondary` | `#8E8E93` |
| `colors.error` | `#FF453A` |

Card width formula: `(screenWidth - 16*2 - 12) / 2` — export from `src/utils/layout.ts`.

Shimmer skeletons use `expo-linear-gradient` cycling `#3D3D3D → #4A4A4A` with `Animated.loop`. Images fade in via `expo-image`'s `transition={{ duration: 300 }}`.

## Screen Map

| State | Screen | Key behavior |
|---|---|---|
| `empty` | `LaunchScreen` | Bundled hero photo + "Scan Menu" CTA |
| `loading` | `LoadingScreen` | `ActivityIndicator` + "Reading menu..." |
| `results` | `GridScreen` | 2-col `FlatList`, max 5 dishes, shimmer → fade-in images |
| `error` | `ErrorScreen` | Amber inline banner + "Try again" re-triggers picker |

`GridScreen` also has a detail `Modal` (slide animation) for full-screen dish view.

## Cap and Limits

- Max 5 dishes rendered (show "Showing top 5 dishes" caption if Gemini returns more)
- 20s `AbortController` timeout on Gemini call
- 30s timeout per Pollinations image; show error card in grid position if exceeded
- Rapid double-tap guard on "Scan Menu" to prevent duplicate picker presentations

## Testing

Jest + React Native Testing Library. Priority order:
1. `__tests__/geminiService.test.ts` — parse valid JSON, throw on empty array, throw on malformed JSON, timeout with fake timers, compression under 300KB
2. `__tests__/pollinations.test.ts` — valid URL output, 80-char truncation, special-char encoding
3. `__tests__/App.test.tsx` — state transition smoke tests (optional)
