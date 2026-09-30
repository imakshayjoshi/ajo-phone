<div align="center">

  <img src="composeApp/src/commonMain/composeResources/drawable/app_logo_wordmark.png" alt="AJO Phone" width="300" />

  <p>
    AJO Phone — movies, shows, and 2000+ live TV channels on your phone.
    Built on an open-source media engine (GPL-3.0). Bring your own sources.
  </p>

  [APK downloads](https://github.com/imakshayjoshi/ajo-phone/releases/latest)

</div>

## Get AJO Phone

- Android APK: [Releases](https://github.com/imakshayjoshi/ajo-phone/releases/latest)
- Live TV: the AJO Live source is installed automatically on first launch
  (2000+ channels from [ajo-live](https://github.com/imakshayjoshi/ajo-live))
- In-app updates pull straight from this repo's GitHub Releases

## Build from source

```bash
git clone https://github.com/imakshayjoshi/ajo-phone.git
cd ajo-phone
./gradlew :androidApp:assembleFullRelease
```

Kotlin Multiplatform, Jetpack Compose, Media3 + MPV. Requires Android Studio,
a JDK, and the Android SDK (`local.properties` with `sdk.dir`).

iOS: the iosApp target is included but not part of AJO releases yet.

## License

GPL-3.0. This project is built on the Nuvio open-source media app
(https://github.com/NuvioMedia) — source and license terms included in this
repository per the GPL.

---

Upstream Nuvio Mobile README preserved at [README.nuvio-upstream.md](README.nuvio-upstream.md).
