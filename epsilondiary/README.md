# Epsilon Diary - Android TWA Project (macOS)

This is the Bubblewrap Android TWA project for **Epsilon Diary** (`app.web.epsilondiary.twa`).

---

## Quick Build Command

```bash
cd ~/Documents/Projects/schools_custom_apps/epsilondiary

# Build signed release App Bundle (.aab)
ANDROID_HOME=$HOME/Library/Android/sdk JAVA_HOME=$(/usr/libexec/java_home -v 17) ./gradlew bundleRelease
cp app/build/outputs/bundle/release/app-release.aab app-release-bundle.aab
```

### Signing Credentials
* **Keystore Path**: `~/Documents/Projects/schoolsgo-web/app_configs/epsilondiary/playstore/epsilondiary.keystore`
* **Key Alias**: `my-key-alias`
* **Store Password**: `_YwMpqh6ceNp`
* **Key Password**: `_YwMpqh6ceNp`

---

## Output Files

* **Signed Release App Bundle (`.aab`)**: `./app-release-bundle.aab` (Upload to Google Play Console)

---

## App Details

* **Package ID**: `app.web.epsilondiary.twa`
* **Web App Host**: `epsilondiary.web.app`
* **Additional Trusted Origin**: `https://epsilondiary.com`
* **Target SDK**: `36` (Android 16)
