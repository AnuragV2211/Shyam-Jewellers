# Shyam Jewellers - Girvi app (Android)

A native Android app that wraps the girvi management screens. It works fully offline.
Data is kept on the phone, so use Settings > Export / Share backup regularly.

## Get the APK without installing anything (free, GitHub)

1. Create a free account at github.com and make a new **private** repository.
2. Upload everything in this folder to it (drag and drop on the "uploading an existing file" page).
   Make sure the hidden `.github` folder and `shyam-release.jks` are included.
3. Open the **Actions** tab > **Build APK** > **Run workflow**.
4. After about 3-5 minutes open the finished run and download **Shyam-Jewellers-APK**.
   Unzip it to get `app-release.apk`.
5. Send the APK to your phone and open it. Allow "Install unknown apps" when asked.

## Build with Android Studio instead

Open this folder in Android Studio, wait for the Gradle sync, then
Build > Build APK(s). The file is in `app/build/outputs/apk/release/`.

## Updating the app later

Change `app/src/main/assets/index.html`, raise `versionCode` in `app/build.gradle`
and build again. The new APK installs over the old one and keeps all data,
because every build is signed with the same key (`shyam-release.jks`).
Do not lose that file and do not change its password.
