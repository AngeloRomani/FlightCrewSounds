# Flight Crew Sounds

An Android soundboard prototype for airline cabin/flight-crew style audio, built with Kotlin, Jetpack Compose and a local-asset audio player.

## Features
- Dark Aviation interface.
- Master, announcements and music volume sliders.
- START button.
- Floating overlay bubble (transparent background, thin white outline, white audio icon).
- Airline list and five sound controls per airline.
- Back to airlines and Close App actions.
- Offline playback from `app/src/main/assets/airlines/<airline-id>/`.

## Build with GitHub Actions
1. Create a GitHub repository and upload/push this project.
2. Push to `main` or `master`.
3. Open **Actions** → **Build Android APK**.
4. Download the `flight-crew-sounds-debug-apk` artifact from the completed workflow.

The workflow uses JDK 17 and Gradle 8.9 and runs `:app:assembleDebug`.

## Build locally
Open the project in Android Studio (recent version with Android Gradle Plugin 8.7.3 support), allow Gradle sync, then run the `app` configuration or execute:

```bash
gradle :app:assembleDebug
```

## Add your own audio
Place five MP3, OGG or WAV files in each airline folder using these exact names:

- `boarding.mp3`
- `safety.mp3`
- `takeoff.mp3`
- `turbulence.mp3`
- `landing.mp3`

Example:

```text
app/src/main/assets/airlines/emirates/boarding.mp3
app/src/main/assets/airlines/emirates/safety.mp3
...
```

The app checks for `.mp3`, `.ogg`, then `.wav`. Missing files produce an on-screen message instead of crashing. The repository intentionally contains no copyrighted airline recordings or commercial boarding music; use audio you own, created yourself, or are licensed to use.

## Overlay permission
Android requires the user to explicitly grant **Display over other apps** permission. On first START, Android opens the relevant settings page. Return to the app and press START again. The overlay service runs as a foreground service with a persistent notification for better reliability on modern Android versions.

## Notes
- This is a debug-build starter project; configure a release signing key before publishing.
- Android may restrict overlays on the lock screen or in some secure/system screens.
- The floating bubble is implemented as an application overlay, not Android's native Picture-in-Picture mode, so it can have the requested transparent square appearance.
