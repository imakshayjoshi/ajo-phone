# AJO Phone

AJO Phone is an Android phone app for movies, shows and live TV channels, built on the Nuvio open-source engine. It is the phone companion to [AJO TV](https://github.com/imakshayjoshi/ajo-tv).

## Features

- Movies, shows and 2000+ live TV channels on Android
- Live channels provided by the companion [ajo-live](https://github.com/imakshayjoshi/ajo-live) Stremio addon
- Built for Android phones

## Tech stack

- React and Vite (see `package.json`)
- Capacitor, with the Android project in `android/`
- hls.js for HLS playback in the web layer

## Downloads

Release downloads are published in the companion [ajo-releases](https://github.com/imakshayjoshi/ajo-releases) repository.

## Build

```bash
npm install
npm run dev
npm run build
```

`npm run dev` starts local development; `npm run build` creates the production build.

## Maintenance

Actively maintained by its sole maintainer, [@imakshayjoshi](https://github.com/imakshayjoshi), alongside the AJO TV app and the ajo-live addon.

## Contributing

Issues and pull requests are welcome. Please open an issue to discuss larger changes first.

## License

GPL-3.0. See [LICENSE](LICENSE).
