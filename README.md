# DISH — AI Menu Scanner

Point your camera at any restaurant menu. Get instant AI-generated dish previews with personalized recommendations.

Built with **Expo** · **Gemini 2.0 Flash** · **React Native** · **TypeScript**

---

## Screenshots

| Launch | Scan | Grid |
|--------|------|------|
| ![Launch screen](screenshots/launch.png) | ![Scan screen](screenshots/scan.png) | ![Dish grid](screenshots/grid.png) |

| Dish Detail | Result | Error |
|-------------|--------|-------|
| ![Dish detail modal](screenshots/detail.png) | ![Dish result](screenshots/result.png) | ![Error screen](screenshots/error.png) |

---

## Features

- **Instant menu scanning** — photograph any menu; Gemini Vision reads and extracts every dish
- **AI dish images** — each dish gets a generated preview photo via Pollinations.ai (no key required)
- **Taste profile** — set dietary preferences, allergens, spice tolerance, and loved/avoided ingredients
- **Personalized ranking** — Gemini re-scores dishes against your profile and surfaces the best matches
- **Scan history** — every past scan is saved locally with menu thumbnail and dish previews
- **Dark-only UI** — aurora-gradient design system with amber accents

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Expo (managed workflow) · React Native 0.81 |
| Language | TypeScript 5.9 |
| AI — menu parsing | Gemini 2.0 Flash (vision) |
| AI — dish images | Pollinations.ai (free, no key) |
| State management | `useState` state-machine in `App.tsx` — no navigation library |
| Local storage | `@react-native-async-storage/async-storage` |
| Image handling | `expo-image`, `expo-image-manipulator`, `expo-image-picker` |
| Animations | `expo-linear-gradient`, `LayoutAnimation` |

---

## Getting Started

### Prerequisites

- Node.js 18+
- [Expo Go](https://expo.dev/client) on your phone, or Xcode for the iOS Simulator
- A [Gemini API key](https://aistudio.google.com/app/apikey) (free tier works)

### Setup

```bash
git clone https://github.com/YOUR_USERNAME/dish-generator.git
cd dish-generator/app
npm install
```

Create `.env` in the `app/` directory:

```
EXPO_PUBLIC_GEMINI_KEY=your_key_here
```

### Run

```bash
# From app/
npx expo start          # scan QR with Expo Go
npx expo start --ios    # open in iOS Simulator
npx expo start --android
```

---

## Project Structure

```
dish-generator/
├── app/
│   ├── App.tsx                     # State machine — all screen transitions live here
│   ├── src/
│   │   ├── screens/
│   │   │   ├── LaunchScreen.tsx    # Hero + Scan / History / Profile CTAs
│   │   │   ├── ScanScreen.tsx      # Camera capture
│   │   │   ├── LoadingScreen.tsx   # Spinner while Gemini processes
│   │   │   ├── GridScreen.tsx      # 2-col dish grid, detail modal, rescan FAB
│   │   │   ├── ErrorScreen.tsx     # Inline amber error banner + retry
│   │   │   ├── HistoryScreen.tsx   # Previous scans list
│   │   │   ├── ProfileScreen.tsx   # Taste preference editor
│   │   │   └── DishModal.tsx       # Full-screen dish detail slide-up
│   │   ├── services/
│   │   │   ├── geminiService.ts    # Menu photo → Dish[] via Gemini Vision
│   │   │   ├── tasteAnalyzer.ts    # Re-scores dishes against taste profile
│   │   │   ├── historyService.ts   # AsyncStorage read/write for scan history
│   │   │   └── profileService.ts   # AsyncStorage read/write for taste profile
│   │   ├── utils/
│   │   │   ├── pollinations.ts     # Builds Pollinations image URLs
│   │   │   └── layout.ts           # Card width formula
│   │   ├── theme.ts                # Design tokens (colors, aurora gradients)
│   │   └── types/                  # Shared TypeScript types
│   └── assets/                     # App icon, splash, hero photo
├── designs/                        # HTML mockups (reference only, not in build)
└── screenshots/                    # App screenshots for this README
```

---

## How It Works

1. **Capture** — user photographs a menu; `expo-image-manipulator` compresses it to max 1024px / JPEG 0.7
2. **Parse** — compressed image is base64-encoded and sent to Gemini 2.0 Flash with a structured prompt; response is parsed into `Dish[]`
3. **Images** — each dish name + description is turned into a Pollinations.ai URL (description truncated to 80 chars)
4. **Personalize** — if a taste profile exists, a second Gemini call scores each dish and adds a match analysis
5. **Display** — up to 5 dishes render in a 2-column grid with shimmer skeletons that fade into loaded images
6. **Save** — the scan (menu URI + dishes) is appended to local history

---

## Limits & Guardrails

| Limit | Value |
|---|---|
| Max dishes rendered | 5 (shows "Showing top 5 dishes" if more found) |
| Gemini call timeout | 20 s (`AbortController`) |
| Pollinations image timeout | 30 s per image; error card shown if exceeded |
| Double-tap guard | Prevents duplicate picker presentations |

---

## Running Tests

```bash
# From app/
npx jest                                        # all tests
npx jest --testPathPattern="geminiService"      # single file
npx tsc --noEmit                                # type-check only
```

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `EXPO_PUBLIC_GEMINI_KEY` | Yes | Gemini API key from Google AI Studio |

Never commit `.env` — it is listed in `.gitignore`.

---

## License

MIT
