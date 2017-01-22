***

1. [Installing Unity](#unity)
2. [Building for Android](#android)
3. [Building for iOS](#ios)

***

# Unity

1. Download [Unity](https://unity3d.com/get-unity/download?ref=personal), version 5.5.0 at the beginning of the 2017 Spring semester. Click on *Download Installer*. Once the installer is downloaded, open it.

2. When prompted which components you should install, *make sure to tick the platform you will develop for* (i.e. Android Build Support and/or iOS Build Support and/or Mac Build Support)

![Unity Components Installation](https://github.com/pierredepaz/alternate-realities/blob/master/assets/img/unity_modules.png)


# Android

1. Downloading and installing Unity *with the Android Build Support* **is not enough**. You need to install Android-specific too.

2. Start by downloading [the latest JDK](www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (JDK 8 at the beginning of Spring 2017). Install it **and remember where you install it**.

3. Then, download [Android Studio](https://developer.android.com/studio/index.html). Android Studio is the easiest way to install the Android SDK. Go through all of the installation steps with the default settings.

4. Once you've installed the Android SDK, open it and go to **Preferences > Appearance > System Settings > Android SDK**. Tick the checkboxes for **Build-Tools, Platform-Tools** and **SDK Tools**.

![Installing Components](https://github.com/pierredepaz/alternate-realities/blob/master/assets/img/android_sdk.png)

5. Next time you build a project in Unity for Android, it will ask you to locate the JDK and the Android SDK. Browse to the install location and select the respective install folders.


# iOS

1. Download and install [XCode](https://developer.apple.com/xcode/), which will allow Unity to communicate to your iPhone.

2. Done!

3. Just kidding. Once you build a project with Unity, Unity will generate an XCode project folder. You will then need to open the `.xproj` file, which should automatically open in XCode. In XCode, press the Play button at the top left, with your iPhone tethered and the VR app should launch on the device.