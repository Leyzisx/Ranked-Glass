# Ranked Glass — Android widget scaffold

A starter Android Studio project for a 4x4 Brawl Stars Ranked home-screen widget.

## Current state
- Native Android App Widget provider and 4x4 sizing metadata.
- HyperOS-inspired glass visual treatment.
- Placeholder ELO, next-rank progress, and match-history areas.
- No API key is embedded in the app.

## Important API architecture
The official Brawl Stars API requires a developer token and IP allowlisting. Do not put that token in this Android app.
The intended architecture is:

Android widget -> your HTTPS backend -> official Brawl Stars API

The backend should store the API token as a server secret, request `/players/{playerTag}` and `/players/{playerTag}/battlelog`, normalize the response, and return only the fields needed by the widget.

Player tag for initial configuration: `#2UVJGRLUOV`

## Open
1. Install Android Studio.
2. Choose **Open** and select this project folder.
3. Let Gradle sync.
4. Build and install the app on your Android phone.
5. Add the Ranked Glass widget from the launcher widget picker.

This is a UI/project scaffold, not yet a connected live-statistics release. Exact rank/ELO fields and rank thresholds must be verified against the live API schema before displaying progression.


## Build APK without Android Studio (GitHub Actions)
1. Create a new repository on GitHub.
2. Upload the contents of this ZIP to the repository (keep the `.github/workflows/build.yml` path).
3. Open the repository's **Actions** tab.
4. Select **Build Ranked Glass APK** and press **Run workflow**, or push to `main`.
5. When the run finishes, open it and download the `RankedGlass-debug` artifact.
6. Extract the artifact ZIP on your phone and install `app-debug.apk`.

GitHub Actions builds the APK in the cloud; Android Studio is not needed.
