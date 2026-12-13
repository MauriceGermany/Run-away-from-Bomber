# Run Away From Bomber

A 3D game built with Three.js and packaged with Capacitor for web, Android, and iOS.

- **Play in Browser (GitHub Pages):** [](https://mauricegermany.github.io/Run-away-from-Bomber/)- **Downloads (APK & IPA):** https://github.com/MauriceGermany/Run-away-from-Bomber/releases

## One-Time Setup (when build from source code)
1. Install Node.js (current LTS version): https://nodejs.org
2. Run inside the project folder:
   ```bash
   npm install
   npm run prepare-www
   ```
   `prepare-www` downloads Three.js so the app can also run offline.
3. Add platforms:
   ```bash
   npx cap add android
   npx cap add ios
   ```

## Android (.apk)
1. Install Android Studio: https://developer.android.com/studio
2. Run `npm run android` (opens the project in Android Studio)
3. Wait for Gradle to finish syncing.
4. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Find the output at `android/app/build/outputs/apk/debug/app-debug.apk`.
   To install on a device: transfer and open the APK (allow installs from unknown sources).
   For the Play Store, use **Build > Generate Signed Bundle / APK** instead.

## iOS (.ipa)
1. Make sure Xcode is installed. If Capacitor asks for CocoaPods: `sudo gem install cocoapods` (or `brew install cocoapods`).
2. Run `npm run ios` (opens the project in Xcode)
3. In Xcode, select **App** on the left, then open **Signing & Capabilities**:
   - Choose a **Team** (a free Apple ID works for testing on your own iPhone for 7 days).
   - Change the **Bundle Identifier** to your own, e.g. `de.yourname.runaway`.
4. Connect your iPhone via cable, pick it as the target device, and click **Run**.
5. To export an `.ipa`: **Product > Archive**, then **Distribute App** in the Organizer (Ad Hoc / Development for sharing, App Store Connect for the App Store – requires a paid Apple Developer account).

## After Game Updates
Edit `www/index.html`, then run `npx cap sync` and rebuild the app.

## Optional
- **Lock orientation:** For Android, add `android:screenOrientation="sensorLandscape"` to the activity in `android/app/src/main/AndroidManifest.xml`. For iOS, select only Landscape under **General > Deployment Info** in Xcode.
- **App Icon:** Run `npm i -D @capacitor/assets`, add a `1024x1024` image at `assets/icon.png`, and run `npx capacitor-assets generate`.
