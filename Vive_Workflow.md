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
