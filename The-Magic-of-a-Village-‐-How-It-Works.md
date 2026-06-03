# How It Works
It all boils down to one simple idea: **Unique Spawnpoints**.
<br>This gives you the opportunity to put players into their own spot, whether it's individual rooms, houses, pods, etc.

Simply put, you want to teleport the player to a specified spot determined by what info the player has, usually through their display name.
This can only be done through Udon.

If you don't want to make this system yourself, there are people who have done it before! We suggest you try out [fiaKaiera's Unique Spawnpoints](https://github.com/fiaKaiera/vpm-listing/tree/main/Packages/net.fiakaiera.spawnpoints#unique-spawnpoints).

# Using Display Name
The user ID and username are inaccessible via Udon, so the only way to determine users is through their Display Name.
<br>Even if display names are unique, other users *can* take over old display names.

> [!NOTE]
> It's best to copy the display name from the VRChat website, as character conversions occur, including space.
> <br>**Example:** `==Cat==` vs `＝＝Cat＝＝`, the latter being the correct one.

The following example teleports the `LocalPlayer`'s location to a specified `Transform` if the specified `displayName` matches.
<br>Even though using the following example is usable on its own, unless you only plan to detect one user, do not use this as there are better ways of teleporting multiple users to their destinations.

It's important that you add a slight delay of at least 10 frames before you teleport the player. Otherwise it would simply outright fail.

## UdonSharp
```csharp
// From vrc-shared-spaces by fiaKaiera
// https://github.com/fiaKaiera/vrc-shared-spaces (MIT license)

const int FRAME_DELAY = 10;

VRCPlayerApi localPlayer;
[SerializeField] string playerDisplayName = "DatOneMFInParticular";
[SerializeField] Transform teleportLocation;

void Start()
{
   localPlayer = Networking.LocalPlayer;
   if (localPlayer.displayName == playerDisplayName)
      SendCustomEventDelayedFrames(nameof(TeleportLocalPlayer), FRAME_DELAY);
}

public void TeleportLocalPlayer() =>
   localPlayer.TeleportTo(teleportLocation.position, teleportLocation.rotation, VRC.SDKBase.VRC_SceneDescriptor.SpawnOrientation.Default, false);
```

# Using PlayerData
The `PlayerData` class can be used to store user info through persistence.
<br>This system does fail when the PlayerData gets corrupted or wiped at any point.
<br>The user can reset their own user data as well from the world's menu.

The following example teleports the `LocalPlayer`'s location to a specified `Transform` if the specified key and value pair is present and matching within the `LocalPlayer`'s `PlayerData`. An event to save the player's spawn location to the `Transform` (`SaveLocation()`) is included, but not modifying or removing it.

You can opt to instead code your own solution that saves the location and rotation as a list of doubles, or the transform's name or index of a Transform array as object references cannot be saved in persistence.

Even though the following example is usable on its own, unless you only plan to detect one user, do not use this as there are better ways of teleporting multiple users to their destinations.

## UdonSharp
```csharp
// From vrc-shared-spaces by fiaKaiera
// https://github.com/fiaKaiera/vrc-shared-spaces (MIT license)

VRCPlayerApi localPlayer;
[SerializeField] string persistenceKey = "LocationSaved";
[SerializeField] string persistenceValue = "Yes";
[SerializeField] Transform teleportLocation;

public override void OnPlayerRestored(VRCPlayerApi player)
{
   if (player != Networking.LocalPlayer) return;
   if (PlayerData.TryGetString(player, persistenceKey, out string value)) {
      if (value == persistenceValue)
         SendCustomEvent(nameof(TeleportLocalPlayer));
   }
}

public void TeleportLocalPlayer() =>
   localPlayer.TeleportTo(teleportLocation.position, teleportLocation.rotation, VRC.SDKBase.VRC_SceneDescriptor.SpawnOrientation.Default, false);

// Call this as an event or function to save the player's location
public void SaveLocation() =>
   PlayerData.SetString(persistenceKey, persistenceValue);
```