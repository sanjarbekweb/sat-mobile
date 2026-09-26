# SAT Mobile

An Expo/React Native starting point for a mobile application. The current published version contains the Expo welcome and explore screens, themed components, and platform-specific tabs. SAT questions, lessons, scoring, and authentication have not yet been implemented.

## Stack

Expo SDK 57, React Native 0.86, React 19, TypeScript, and Expo Router. Exact dependency versions are recorded in `package.json`.

## Development

Install a Node.js version supported by this Expo SDK, then:

```sh
npm install
npm start
```

Use the terminal's platform controls or the scripts below. A native device/emulator needs a client or development build compatible with SDK 57.

| Command | Purpose |
| --- | --- |
| `npm run android` | Start Expo and open Android |
| `npm run ios` | Start Expo and open iOS; local simulator requires macOS/Xcode |
| `npm run web` | Open the web version |
| `npm run lint` | Run Expo lint |

## Structure

- `src/app/` — file-based routes and root layout.
- `src/components/` — themed views, tabs, and starter UI.
- `src/constants/theme.ts` — theme values.
- `src/hooks/` — theme and color-scheme hooks.
- `app.json` — Expo app configuration.

`npm run reset-project` is a scaffold-reset helper, not a normal startup step. Read `scripts/reset-project.js` before using it because it moves/removes starter directories.

There is no backend or environment configuration required by the starter screens, and no automated test script is declared. See [LICENSE](LICENSE).
