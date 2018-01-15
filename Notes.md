***

1. [Installing Unity](#unity)
2. [Building for Android](#android)
3. [Building for iOS](#ios)
4. [Build Settings in Unity](#settings)
5. [Getting Started w/ HTC Vive](#vive)
6. [Vive Input Script](#input)

***

# Unity

1. Download [Unity](https://unity3d.com/get-unity/download?ref=personal), version 2017.3 at the beginning of the 2018 Spring semester. Click on *Download Installer*. Once the installer is downloaded, open it. If you're on Linux, go at the bottom of [this page](https://forum.unity.com/threads/unity-on-linux-release-notes-and-known-issues.350256/page-2)

2. When prompted which components you should install, *make sure to tick the platform you will develop for* (i.e. Android Build Support and/or iOS Build Support and/or Mac Build Support)

![Unity Components Installation](https://github.com/pierredepaz/alternate-realities/blob/master/assets/img/unity_modules.png)

3. Download the Cardboard SDK from [here](pierredepaz.net/data/cardboardSDK.unitypackage)

# Android

1. Downloading and installing Unity *with the Android Build Support* **is not enough**. You need to install Android-specific too.

2. Start by downloading [the latest JDK](www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (JDK 8 at the beginning of Spring 2017). Install it **and remember where you install it**.

3. Then, download [Android Studio](https://developer.android.com/studio/index.html). Android Studio is the easiest way to install the Android SDK. Go through all of the installation steps with the default settings.

4. Once you've installed the Android SDK, open it and go to **Preferences > Appearance > System Settings > Android SDK**. Tick the checkboxes for **Build-Tools, Platform-Tools** and **SDK Tools**.

![Installing Components](https://github.com/pierredepaz/alternate-realities/blob/master/assets/img/android_sdk.png)

5. Next time you build a project in Unity for Android, it will ask you to locate the JDK and the Android SDK. Browse to the install location and select the respective install folders.


# iOS

1. Download and install [XCode](https://developer.apple.com/xcode/), which will allow Unity to communicate to your iPhone. Sign in to XCode with your Apple ID, which should be linked to a Personal Developer Account.

2. Done!

3. Just kidding. Once you build a project with Unity, Unity will generate an XCode project folder. You will then need to open the `.xproj` file, which should automatically open in XCode. In XCode, press the Play button at the top left, with your iPhone tethered and the VR app should launch on the device.


# Settings

1. Now that we've installed all necessary software in order to build on Android or Unity, there are a few settings we need to look at before launching the build.In Unity, select **File > Build Settings**.

2. In the bottom left list, select the platform you want to build for (Android, iOS, Desktop), and click on **Switch Platforms**. The current platform is the one with the Unity Logo next to it. It might take some time to switch from one platform to another, as assets get converted to the appropriate format.

3. Then, click on **Player Settings**. At the very top, change *Company Name* and *Product Name* to something unique (i.e., not *Google* and *Youtube* -you could pick, for example *AltReal2017* and *FirstTest*). This will only be public if you decide to put your VR app on the Play Store or on the App Store.

4. Click on **Resolution and Presentation** to expand that menu. Under the section **Orientation > Default Orientation**, select **Landscape Left** from the dropdown menu.

5. In **Other Settings**, change the **Bundle Identifier** so that it matches the Company Name and Product Name that you've chosen at the beginning (which would be, in our case, *com.AltReal2017.FirstTest*).

6. For Android, set the **Minimum API Level** to **19** (Android 4.4 KitKat). For iOS, set **Target Minimum iOS Version** to **7.0**.

7. Done! Click Build and Run.


# Vive

These steps will get you through the basic requirements to run a Vive application, including running SteamVR, downloading the SDK and using the Vive prefab.

0. Open the Steam application. On the Library window, click on VR at the top right. This initializes the SteamVR environment and lets you know if it can see/connect to the headset and controllers.

1. Open a new project in Unity

2. Open the Asset Store (Window > Asset Store) and search for **SteamVR**

![SteamVR- Asset Store](https://github.com/pierredepaz/alternate-realities/blob/master/assets/img/assetstore.png)

3. Click Download. Once the package is downloaded, it will ask you which parts you want to import. Select All.

4. You should now have a **SteamVR** folder in your Assets folder.

5. Go to SteamVR > Prefabs and drag the **CameraRig** prefab into the scene.

![CameraRig Prefab](https://github.com/pierredepaz/alternate-realities/blob/master/assets/img/camerarig.png)

6. Press Play, and you should be good to go!


# Input

Here is how to get input from each Vive controller independently.

1. Open [InputManager.cs](https://raw.githubusercontent.com/pierredepaz/alternate-realities/master/06_3d_models_controllers/ViveController_Boilerplate/Assets/InputManager.cs). Save it as **InputManager.cs**.

2. Import that script inside your Vive Unity project, either by dragging and dropping it into the Assets folder or by going to `Assets > Import New Asset...` and selecting InputManager.cs

3. Once that script is in your folder. You have to add it as a Component to **each** of the Vive Controllers (they are children GameObjects attached to the [CameraRig]. You can do so by either dragging and dropping the script on each Controller GameObject or by going on each GameObject and, in the Inspector window, clicking `Add Component > Scripts > InputManager.cs`

4. If you press play, and if SteamVR is running, you should see `Debug.Log()` messages in your console whenever you press the controller buttons or touch the touchpad.

5. Write the code that you want to be triggered on each action where the respective `Debug.Log()` messages are.

#### Debugging Workflow

The best way to go about working with Vive Controllers with controllers is to have a 'InteractionManager' object. That object should have all of the code that you want to execute whenever any interaction happens. Attach a script to that manager (in the [Week 06 project]() I called it `Interactions.cs`).

Inside `Interactions.cs`, you should declare **public** functions that will do whatever you want to happen when there is a specific interaction (e.g. a Trigger is pressed). Say we call it `MyFunction()`.

Back in the `InputManager.cs` script, you can directly call whatever function you want by writing something along the lines of:
`GameObject.Find("InteractionManager").GetComponent<Interactions>().HandleLeftTriggerPressed();`
And the code that you wrote in `Interactions.cs` should execute!

This way, you can work on your interactions by writing all of your interaction inside `public void MyFunction(){...}` and it can be called either through the controllers or through something along the lines of `Input.GetMouseButtonDown(0)`!
