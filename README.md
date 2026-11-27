# SAT Mobile

A mobile app for SAT preparation, built with Expo and React Native.

> **Status: early setup.** The project has its navigation, theming, and core libraries in place. The SAT features themselves are not built yet.

## Planned stack

| Area | Tools |
| --- | --- |
| App | Expo, React Native, Expo Router (file-based routing) |
| Styling | NativeWind (Tailwind CSS for React Native) |
| Data | Supabase (backend), Expo SQLite + Drizzle ORM (offline storage) |
| State | Zustand, TanStack Query |
| UI | Reanimated, Gesture Handler, Expo Image, Expo Symbols |

## Getting started

```bash
npm install
npm start          # then press a for Android, i for iOS, or w for web
```

| Command | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` / `npm run ios` / `npm run web` | Open on a platform |
| `npm run lint` | Lint with Expo's ESLint config |

## Project structure

```
src/
  app/          Screens (Expo Router)
  components/   Shared UI (themed text and views, tabs)
  constants/    Theme tokens
  hooks/        Color-scheme and theme hooks
assets/         Icons and images
```

## Development note

This project uses a recent Expo SDK. Check the matching version of the [Expo docs](https://docs.expo.dev/) before adding features, since APIs change between SDK versions.
