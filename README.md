# React Native Navigation

A small Expo example for learning native-stack navigation with React Navigation. It has three screens—Home, Profile, and About—and shows the difference between opening a named route with `navigate` and returning to the previous screen with `goBack`.

## Try it locally

From the project folder, install the locked dependencies and start Expo:

```sh
npm ci
npm start
```

Choose a supported device or simulator from the Expo menu. With a suitable emulator or simulator already installed, use `npm run android` or `npm run ios`.

## Where to look

- [`App.js`](App.js): The three screens, stack registration, and navigation buttons.
- [`app.json`](app.json): Expo app configuration and platform assets.
- [`package.json`](package.json): Dependencies and development scripts.

`npm run lint` runs the project's Expo lint command. This is a navigation exercise, not a production app; it does not use a backend or an account service.

See [LICENSE](LICENSE) for licensing information.
