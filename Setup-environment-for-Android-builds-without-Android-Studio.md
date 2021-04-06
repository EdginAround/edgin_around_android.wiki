# Introduction

Android Studio is known for it's slowness and high memory consumption. Fortunately you don't need it at all to develop an application for Android. All the steps - from building an APK to running and debugging an application - can be done using command-line tools only.

This page describes how to setup such an environment. It is assumed you use `bash` (works on Linux, Mac and Windows) but the steps can be generalized to any shell.

# Install Android command-line tools

Go to the [Android Studio download page](https://developer.android.com/studio), scroll down to section `Command line tools only` and download one of SDK tool packages suitable for your operating system.

Create a new directory on a disk with a lot of free space to store Android SDK and save the path in `ANDROID_SDK_ROOT` environment variable, e.g.
```
export ANDROID_SDK_ROOT=/mnt/data/AndroidSDK/
```

Create a new directory named `cmdline-tools` inside `$ANDROID_SDK_ROOT`:
```
mkdir "$ANDROID_SDK_ROOT/cmdline-tools"
```

Unzip to that directory the command line tools you downloaded (it should create a new directory called `cmdline-tools`) and rename the extracted directory to `tools`
```
mkdir "$ANDROID_SDK_ROOT/cmdline-tools/cmdline-tools" "$ANDROID_SDK_ROOT/cmdline-tools/tools"
```

Using `sdkmanager` accept all licenses:
```
$ANDROID_SDK_ROOT/cmdline-tools/tools/bin/sdkmanager --licenses
```

You will frequently use `adb` tool. You may consider adding `$ANDROID_SDK_ROOT/platform0tools` to your `$PATH`.

# Install `gradle`

`gradle` is the most commonly used build system for android (like `cargo` for Rust or `npm` for JavaScript).

On Linux you can install it from repositories, although some distributions might provide a very old version. If that's the case or you use different operating system you can download `gradle` from its [home page](https://gradle.org/install/).

# Checks

At this point you should be able to compile Android apps with:
```
gradle build
```
run unit tests with
```
gradle test
```
and view logs from Android device connected to your computer via USB using
```
adb logcat
```
