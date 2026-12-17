# Dynamic Notch

An iPhone-style island around the camera for Xiaomi, Redmi and POCO phones. Needs Android 11 or later.

It shows calls, music, timers, navigation, recordings, downloads, the hotspot and the flashlight while they run. It also shows short alerts for charging, low battery, earbuds, Do Not Disturb and sound mode.

## Install

1. Download the APK from the [latest release](https://github.com/Omi6t/dynamic-notch-releases/releases/latest).
2. Open it and allow installs from your browser if Android asks.
3. Open Dynamic Notch and follow the **Setup** tab.

If Android says "Restricted setting", open App info, tap the three dots and choose **Allow restricted settings**.

The app checks this page once a day for a new version. It uses the internet for nothing else.

## Banking apps

The app works without accessibility. If you turn on **Above the status bar**, it uses an accessibility service. Choose your banking apps in the **Ignored** tab, and the service switches off while one of them is open.

To let the mode return by itself, run this once from a computer:

```
adb shell pm grant com.umer.dynamicnotch android.permission.WRITE_SECURE_SETTINGS
```
