# DISH — AI Menu Scanner

Point your camera at any restaurant menu. Get instant AI-generated dish previews with personalized recommendations.

**Website:** [website-nu-umber-60.vercel.app](https://website-nu-umber-60.vercel.app)

Built with **Expo** · **React Native** · **TypeScript** · **Pollinations.ai**

---

## Features

- **Instant menu scanning** — photograph any menu; AI reads and extracts every dish
- **AI dish images** — each dish gets a generated preview photo via Pollinations.ai (no key required)
- **Taste profile** — set dietary preferences, allergens, spice tolerance, and loved/avoided ingredients
- **Personalized ranking** — AI re-scores dishes against your profile and surfaces the best matches
- **Scan history** — every past scan is saved locally with menu thumbnail and dish previews
- **Dark-only UI** — aurora-gradient design system with amber accents

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Expo (managed workflow) · React Native 0.81 |
| Language | TypeScript 5.9 |
| AI — menu parsing | Any LLM with vision support (Gemini, Groq, etc.) |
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
- An API key for your preferred LLM provider (Gemini, Groq, or any vision-capable model)

### Setup

```bash
git clone https://github.com/YOUR_USERNAME/dish-generator.git
cd dish-generator/app
npm install
```

Create `.env` in the `app/` directory and add your API key:

```
EXPO_PUBLIC_GEMINI_KEY=your_key_here
```

The app is configured for Gemini 2.0 Flash by default, but you can swap in any vision-capable provider (e.g. Groq) by updating `src/config/geminiConfig.ts` and `src/services/geminiService.ts` with your preferred model and endpoint.

### Run on iPhone (Expo Go)

1. Install **[Expo Go](https://apps.apple.com/app/expo-go/id982107779)** from the App Store on your iPhone
2. Make sure your iPhone and Mac are on the **same Wi-Fi network**
3. Start the dev server:

```bash
# From app/
npx expo start
```

4. Open the **Camera app** on your iPhone and scan the QR code shown in the terminal
5. Expo Go will open automatically and load the app

> **Tip:** If the QR scan doesn't connect, press `w` in the terminal to switch to tunnel mode (`npx expo start --tunnel`), which works even across different networks.

### Other targets

```bash
npx expo start --ios      # iOS Simulator (requires Xcode)
npx expo start --android  # Android Emulator (requires Android Studio)
```

---

## How It Works

1. **Capture** — user photographs a menu; `expo-image-manipulator` compresses it to max 1024px / JPEG 0.7
2. **Parse** — compressed image is base64-encoded and sent to a vision-capable LLM with a structured prompt; response is parsed into `Dish[]`
3. **Images** — each dish name + description is turned into a Pollinations.ai URL (description truncated to 80 chars)
4. **Personalize** — if a taste profile exists, a second AI call scores each dish and adds a match analysis
5. **Display** — up to 5 dishes render in a 2-column grid with shimmer skeletons that fade into loaded images
6. **Save** — the scan (menu URI + dishes) is appended to local history

---

## Limits & Guardrails

| Limit | Value |
|---|---|
| Max dishes rendered | 5 (shows "Showing top 5 dishes" if more found) |
| AI call timeout | 20 s (`AbortController`) |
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
| `EXPO_PUBLIC_GEMINI_KEY` | Yes | API key for your chosen LLM provider |

The variable name defaults to `EXPO_PUBLIC_GEMINI_KEY` but you can rename it in `src/config/geminiConfig.ts` to match your provider. Never commit `.env` — it is listed in `.gitignore`.

---

## License

MIT
