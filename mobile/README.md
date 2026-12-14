# QRY-PTI Android

React Native Android browser foundation.

## Run

```bash
cd mobile
npm install
npx expo start
```

For a connected Android device:

```bash
npx expo start --android
```

For a native Android build:

```bash
npx expo run:android
```

## Current foundation

- React Native + Expo
- Android WebView browser surface
- Address/search bar
- Back/forward/reload
- Local history
- Privacy preference persistence
- Third-party cookie control
- QRY-PTI dark browser chrome

## Next native layers

The web app cannot provide OS-level controls. Native Android modules will be added for app-owned secure windows, protected storage, downloads, permissions, and deeper request/content blocking.

## Public Android APK build

The repository includes a manual GitHub Actions workflow at **Actions → QRY-PTI Android APK → Run workflow**. It creates a signed APK using the EAS `preview` profile and attaches the APK plus a SHA-256 checksum to the completed workflow run.

Before running it, configure these repository Actions secrets under **Settings → Secrets and variables → Actions**:

- `EXPO_TOKEN`: an Expo access token. Keep it in GitHub Secrets; never commit it or paste it into chat.
- `EAS_PROJECT_ID`: the UUID of the Expo EAS project linked to this app.

The EAS project must exist and Android signing credentials must be available to EAS. On the first build, EAS may need to create and store the Android keystore. Review the signing prompt and retain access to the EAS account that owns it.

The workflow does not publish the APK as a public release automatically. After testing the downloaded APK, publish it as a GitHub Release and update the website download page to point to that release asset.
