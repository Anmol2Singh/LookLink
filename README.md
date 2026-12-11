# connectx_mobile_app

A new Flutter project.

## Required Android updates

ConnectX 1.0.12 is the first version with the updater. Phones running an older version need one manual install of the signed APK. Future builds must keep the same application ID and signing key and increase the Android version code.

To publish a later signed universal APK from PowerShell with the Android SDK and linked Supabase CLI configured, run:

```powershell
./scripts/publish-android-update.ps1 -Apk <signed-apk-path> -Publish
```

The script verifies the APK signature and version, uploads parts of the single APK, and publishes the manifest only after checking all part sizes. It deletes older release parts after confirming the new manifest. The part size fits the Supabase free-plan object limit. Android users still confirm installation in the system installer. The first update may require allowing installs from ConnectX in Android settings.
