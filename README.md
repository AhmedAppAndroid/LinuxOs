# LinuxOS Run Linux LTS

An Android app project for preparing and launching a Linux LTS userspace on Android.

## Current status

This is the initial Android application scaffold. It does **not** yet install a Linux distribution, include a kernel, or provide a working Linux terminal. Next steps: add a supported userspace (such as Debian), a compatible unprivileged runtime such as PRoot, storage setup, and terminal sessions.

## Build

Open this repository in Android Studio and build the `app` module.

- Language: Java
- Minimum Android version: Android 8.0 (API 26)
- Target SDK: 35

## Important

LinuxOS runs as an Android app. It does not replace Android, change the device kernel, unlock the bootloader, or provide root access.
