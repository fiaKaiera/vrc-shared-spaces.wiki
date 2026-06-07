# How It Works
It all boils down to one simple idea: **Unique Spawnpoints**.
<br>This gives you the opportunity to put players into their own spot, whether it's individual rooms, houses, pods, etc.

Simply put, you want to teleport the player to a specified spot determined by what info the player has, usually through their display name.
This can only be done through Udon.

⚠️ Be careful of teleporting the player instantly. It does not work when players are still loading in the instance. The fastest way of doing it is around 1/10th of a second (or 10 frames) before teleporting. However, it's expected to be visually jarring. So do try to mitigate this, such as sending them to a blank room first or starting the instance with a fade with delay.

> [!TIP]
> If you don't want to make this system yourself, there are people who have done it before! We suggest you try out [fiaKaiera's Unique Spawnpoints](https://github.com/fiaKaiera/vpm-listing/tree/main/Packages/net.fiakaiera.spawnpoints#unique-spawnpoints).

# Using Display Name
The user ID and username are inaccessible via Udon, so the only way to determine users is through their Display Name.
<br>Even if display names are unique, other users *can* take over old display names.

> [!NOTE]
> It's best to copy the display name from the VRChat website, as character conversions occur, including space.
> <br>**Example:** `==Cat==` vs `＝＝Cat＝＝`, the latter being the correct one.

The following example teleports the `LocalPlayer`'s location to a specified `Transform` if the specified `displayName` matches 10 frames after the player has loaded in-world.
<br>Even though using the following example is usable on its own, unless you only plan to detect one user, do not use this as there are better ways of teleporting multiple users to their destinations.

It's important that you add a slight delay of at least 10 frames before you teleport the player. Otherwise it would simply outright fail.

## UdonGraph
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/296d7d23-ceee-4b97-ba07-7f6e406b1ccb" />

You can download the Udon Graph Program Asset [`SpawnByDisplayName.asset` here](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/SpawnByDisplayName.asset) (right-click -> 'Save Link As...') or the [unitypackage](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/VRCSS-UdonGraph-Scripts.unitypackage) and put it inside your project to see its contents and test the script out yourself.

If you don't specify `spawnLocation`, this will default to the `Transform` the UdonBehaviour is placed in.

## CyanTrigger
> [!CAUTION]
> [CyanTrigger will not be receiving any new feature updates](https://github.com/CyanLaser/CyanTrigger#cyantrigger-deprecation), but should continue to work for some time. Long term, [it is recommended to learn the official creation tools](https://creators.vrchat.com/worlds/udon/). If you're versed with CyanTrigger, UdonGraph works similarly, and if you wish to tackle UdonSharp, most functions already act similarly and you only need to know how coding works.

You can download the CyanTriggerProgram [`SpawnByDisplayName.asset` here](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/CyanTrigger/SpawnByDisplayName.asset) (right-click -> 'Save Link As...') or the [unitypackage](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/VRCSS-CyanTrigger-Scripts.unitypackage) and put it inside your project to see its contents and test the script out yourself.

⚠️ Do not forget to set the `spawnLocation` variable for the script to run.

## UdonSharp
⚠️ Remember to set the `spawnLocation` variable on the GameObject for the script to run, otherwise the script will fail.
```csharp
// From vrc-shared-spaces by fiaKaiera
// https://github.com/fiaKaiera/vrc-shared-spaces (MIT license)

const int FRAME_DELAY = 10;

VRCPlayerApi localPlayer;
[SerializeField] string playerDisplayName = "DatOneMFInParticular";
[SerializeField] Transform spawnLocation;

void Start()
{
    localPlayer = Networking.LocalPlayer;
    if (localPlayer.displayName == playerDisplayName)
        SendCustomEventDelayedFrames(nameof(TeleportLocalPlayer), FRAME_DELAY);
}

public void TeleportLocalPlayer() =>
    localPlayer.TeleportTo(spawnLocation.position, spawnLocation.rotation, VRC.SDKBase.VRC_SceneDescriptor.SpawnOrientation.Default, false);
```
You can download the U# Script [`SpawnByDisplayName.asset` here](https://github.com/fiaKaiera/vrc-shared-spaces/tree/main/samples/UdonSharp) or the [unitypackage](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/VRCSS-UdonSharp-Scripts.unitypackage) and put it inside your project to see its contents and test the script out yourself.

# Using PlayerData
The `PlayerData` class can be used to store user info through persistence.
<br>This system does fail when the PlayerData gets corrupted or wiped at any point.
<br>The user can reset their own user data as well from the world's menu.

The following example teleports the `LocalPlayer`'s location to a specified `Transform` if the specified key and value pair is present and matching within the `LocalPlayer`'s `PlayerData` after the `LocalPlayer` has loaded their `PlayerData` in-world. An event to save the player's spawn location to the `Transform` (`SaveLocation()`) is included, but not modifying or removing it.

You can opt to instead code your own solution that saves the location and rotation as a list of doubles, or the transform's name or index of a Transform array as object references cannot be saved in persistence.

Even though the following example is usable on its own, unless you only plan to detect one user, do not use this as there are better ways of teleporting multiple users to their destinations.

## UdonGraph
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2379a8c5-77f0-4ace-a740-1968f2fb2b7f" />

You can download the Udon Graph Program Asset [`SpawnByPlayerData.asset` here](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/SpawnByPlayerData.asset) (right-click -> 'Save Link As...') or the [unitypackage](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/VRCSS-UdonGraph-Scripts.unitypackage) and put it inside your project to see its contents and test the script out yourself.

If you don't specify `spawnLocation`, this will default to the `Transform` the UdonBehaviour is placed in.

## CyanTrigger
> [!CAUTION]
> [CyanTrigger will not be receiving any new feature updates](https://github.com/CyanLaser/CyanTrigger#cyantrigger-deprecation), but should continue to work for some time. Long term, [it is recommended to learn the official creation tools](https://creators.vrchat.com/worlds/udon/). If you're versed with CyanTrigger, UdonGraph works similarly, and if you wish to tackle UdonSharp, most functions already act similarly and you only need to know how coding works.

You can download the CyanTriggerProgram [`SpawnByPlayerData.asset` here](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/CyanTrigger/SpawnByPlayerData.asset) (right-click -> 'Save Link As...') or the [unitypackage](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/VRCSS-CyanTrigger-Scripts.unitypackage) and put it inside your project to see its contents and test the script out yourself.

⚠️ Do not forget to set the `spawnLocation` variable for the script to run.

## UdonSharp
- ⚠️ The script should contain `using VRC.SDK3.Persistence;`
- ⚠️ Remember to set the `spawnLocation` variable on the GameObject for the script to run, otherwise the script will fail.
```csharp
// From vrc-shared-spaces by fiaKaiera
// https://github.com/fiaKaiera/vrc-shared-spaces (MIT license)

VRCPlayerApi localPlayer;
[SerializeField] string persistenceKey = "LocationSaved";
[SerializeField] string persistenceValue = "Yes";
[SerializeField] Transform spawnLocation;

public override void OnPlayerRestored(VRCPlayerApi player)
{
    if (player != Networking.LocalPlayer) return;
    localPlayer = Networking.LocalPlayer;

    if (PlayerData.TryGetString(player, persistenceKey, out string value)) {
        if (value == persistenceValue)
            SendCustomEvent(nameof(_TeleportLocalPlayer));
    }
}

public void _TeleportLocalPlayer()
{
    if (!Utilities.IsValid(localPlayer)) return;
    localPlayer.TeleportTo(spawnLocation.position, spawnLocation.rotation, VRC_SceneDescriptor.SpawnOrientation.Default, false);
}

// Call this as an event or function to save the player's location
public void SaveLocation() =>
    PlayerData.SetString(persistenceKey, persistenceValue);
```

You can download the U# Script [`SpawnByPlayerData.asset` here](https://github.com/fiaKaiera/vrc-shared-spaces/tree/main/samples/UdonSharp) or the [unitypackage](https://raw.githubusercontent.com/fiaKaiera/vrc-shared-spaces/main/samples/UdonGraph/VRCSS-UdonSharp-Scripts.unitypackage) and put it inside your project to see its contents and test the script out yourself.