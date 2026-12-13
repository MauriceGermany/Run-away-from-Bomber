# Run Away From Bomber – App bauen (Android und iOS)

Das Spiel liegt in `www/index.html`. Capacitor verpackt es in eine echte App.

## Einmalig vorbereiten
1. Node.js (aktuelle LTS-Version) installieren: https://nodejs.org
2. Im Projektordner ausführen:
   ```
   npm install
   npm run prepare-www
   ```
   `prepare-www` lädt three.js herunter, damit die App auch offline funktioniert.
3. Plattformen anlegen:
   ```
   npx cap add android
   npx cap add ios
   ```

## Android (.apk)
1. Android Studio installieren: https://developer.android.com/studio
2. `npm run android` (öffnet das Projekt in Android Studio)
3. Warten, bis Gradle fertig ist.
4. Menü **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Die Datei liegt danach in `android/app/build/outputs/apk/debug/app-debug.apk`.
   Auf dem Handy installieren: Datei übertragen und öffnen (Installation aus unbekannten Quellen erlauben).
   Für den Play Store brauchst du stattdessen **Build > Generate Signed Bundle / APK**.

## iOS (.ipa)
1. Xcode ist installiert. Falls Capacitor nach CocoaPods fragt: `sudo gem install cocoapods` (bzw. `brew install cocoapods`).
2. `npm run ios` (öffnet das Projekt in Xcode)
3. In Xcode links **App** wählen, dann Reiter **Signing & Capabilities**:
   - **Team** auswählen (eine kostenlose Apple-ID reicht zum Testen auf dem eigenen iPhone, die App läuft dann 7 Tage).
   - **Bundle Identifier** auf etwas Eigenes ändern, z. B. `de.deinname.runaway`.
4. iPhone per Kabel anschließen, oben als Ziel wählen und auf **Run** drücken.
5. Für eine .ipa-Datei: **Product > Archive**, danach im Organizer **Distribute App**
   (Ad Hoc / Development zum Weitergeben, App Store Connect für den App Store).
   Dafür ist ein bezahltes Apple-Developer-Konto nötig.

## Nach Änderungen am Spiel
`www/index.html` bearbeiten, danach `npx cap sync` ausführen und die App neu bauen.

## Optional
- Querformat festlegen: Android in `android/app/src/main/AndroidManifest.xml` bei der Activity `android:screenOrientation="sensorLandscape"` ergänzen, iOS in Xcode unter **General > Deployment Info** nur Landscape auswählen.
- App-Icon: `npm i -D @capacitor/assets`, ein Bild `assets/icon.png` (1024x1024) anlegen und `npx capacitor-assets generate` ausführen.
