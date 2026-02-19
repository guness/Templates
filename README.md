# AOSP Templates Host

An Android app that acts as the **Car App Library template host** for Android Automotive OS (AAOS). It renders third-party navigation and other car apps that use the [Android Car App Library](https://developer.android.com/reference/androidx/car/app/package-summary).

## Source

This project is pulled from AOSP:

```
packages/apps/Car/Templates/
```

Browse it on [Android Code Search](https://cs.android.com/android/platform/superproject/+/main:packages/apps/Car/templates/).

## Setup

### 1. Push the permissions file

The XML file grants the host app the privileged permissions it needs. Push it to `/etc/permissions` on the device:

```bash
adb root
adb remount
adb push com.android.car.templates.host.xml /etc/permissions/
adb reboot
```

### 2. Install the app

Build and install via Android Studio, or from the command line:

```bash
cd Host
./gradlew :app:installDebug
```

Or install a pre-built APK:

```bash
adb install -r path/to/app-debug.apk
```

## Requirements

- Android Automotive OS device or emulator (API 29+)
- `adb root` / `adb remount` access (unlocked/eng build)
