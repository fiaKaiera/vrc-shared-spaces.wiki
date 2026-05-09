> Even so, you're still making a VRChat world.
> <br>*...and yet with a purpose.*

# Privacy is important
Since you're creating a world that caters to multiple people, moreso living together in one world, it is important to respect users privacy. There are a couple of ways for a world creator to tailor that, though all of these can be optionally done.

# Access Prevention
The easiest of the options. You only have to prevent anyone from entering a specific area unless they fullfil conditions.

This is as easy as disabling a door with a synced "lock" button. It may be better to have the lock be accessed only by those who are specified to use it, or to set the instance to already be locked when it starts. A good example of this are worlds with access to private rooms for patrons and supporters.

There are also creators who have done it before. Searching "[VRChat door lock](https://www.google.com/search?q=vrchat+door+lock)" should give you decent results. Kaiera has their own [door system](https://github.com/fiaKaiera/vpm-listing/blob/main/Packages/net.fiakaiera.door) as well should you want a realistic-ish door.

However, access prevention ends up not being as effective if you set your rooms too close to each other, allowing other people to overhear each other or when other players pass their camera over into the room. You can manage that with [Audio / Voice Zones](#audio--voice-zones), [Visibility Zones](#visibility-zones), or [Anti-peeking](#anti-peeking).

# Audio / Voice Zones
In Udon, you can manipulate how a user sounds through [Player Audio](https://creators.vrchat.com/worlds/udon/players/player-audio). This solves users trying to overhear any voice inside private areas. You can also manipulate avatar audio this way, so you can mute them inside of private areas.

One robust solution to this is Guribo's [UdonVoiceUtils](https://github.com/Guribo/UdonVoiceUtils). For example, in [Hop Cat Hometown](https://vrchat.com/home/world/wrld_93be5aca-680d-425f-aca3-4486b624a9ef)'s private version, it's used to mute or lessen player voices or avatar sounds inside specific areas, and even as part of a phone calling system.

# Visibility Zones
Visibility Zones dictate what is visible or not depending on where the player is. If they are in the visibility zone, they can see what's inside and hidden when they are outside. This mostly matters to the local player, not to others in the instance, as visibility doesn't really affect whether others are in an area or not.

This is also good to do for performance in general, as even having static objects active can have a performance cost.

Area when a player is present vs not<br>
<img height="300" alt="image" src="https://github.com/user-attachments/assets/c83acc6f-e13d-46c6-b95a-e00a60092696" />
<img height="300" alt="image" src="https://github.com/user-attachments/assets/10cd24e3-5fbc-4566-9591-17f5a3930a60" />

> [!WARNING]
> Be careful when disabling synced objects, especially pickups, as players can bring pickups outside areas.
> Some Udon prefabs need to run in the background or desync when disabled to be then enabled later.
> For pickups, you can make players drop and reset pickups when they exit a visibility zone

In Udon, this is as simple as using a trigger collider and enabling or disabling objects depending on whether they enter or exit an area.

### Simple UdonSharp Snippet
This only disables objects when the player leaves the area and vice-versa. It also starts objects disabled by default when started. This does not prevent players with pickups dropping pickups when they leave the area.
```csharp
// From vrc-shared-spaces by fiaKaiera
// Attach this as a component to a with a trigger collider
// https://github.com/fiaKaiera/vrc-shared-spaces (MIT license)

[SerializeField] GameObject[] objects;
VRCPlayerApi localPlayer;

void Start() {
  localPlayer = Networking.LocalPlayer;
  SetObjectsActive(localPlayer, false);
}

public override void OnPlayerTriggerEnter(VRCPlayerApi player) {
  if (player == localPlayer)
     SetObjectsActive(true);
}

public override void OnPlayerTriggerExit(VRCPlayerApi player) {
  if (player == localPlayer)
     SetObjectsActive(false);
}

void SetObjectsActive(bool active) {
  if (player != localPlayer) return;
  foreach(GameObject object in objects) {
     object.SetActive(active);
  }
}
```

# Anti-peeking
Anti-peeking is a prevention from players or cameras looking inside areas where they are not supposed to.
This is useful for situations where rooms are close to each other, or where one can peek at far away players by exploiting "the void".

You can obstruct the local player's view through several means to prevent them from peeking through walls or within an area.

For puzzle makers, this is a good solution to prevent others from trying to gain the system by looking what's outside.

## Using Boxing
If you have rooms far away from each other, you can simply enclose the room within a cube to block the view. Better if it's set as an Occluder for performance.

> [!WARNING]
> Watch out for having colliders when using boxing, as you can easily make weird collision interaction

- It is important to note that flying cameras fly as far as **15 meters** from the player's position.
- Camera drones also interact with collision. Best to take note of these in situations where the drone can easily get out of bounds.

Boxing from the outside vs inside (normals flipped)
<br><img height="375" alt="image" src="https://github.com/user-attachments/assets/ab9406ae-c85a-409c-8ab0-9a612aafe8e5" />
<img height="375" alt="image" src="https://github.com/user-attachments/assets/89f1f5de-464b-48c5-9519-b754c251ab32" />

## Using Post-processing
The easiest yet most-effective way to do it is through Post-process Volumes if you have post-processing in your scene, as this both obstructs the view of the camera AND the player's vision. However, this does not work on quest, as post-processing doesn't work on quest.

[Example](https://github.com/user-attachments/assets/6e285293-8b23-426f-a903-631e7186081f)

Simply place a trigger collider with a Post-process Volume set to a high priority value and using a profile that only contains Color Grading with a Color Filter set to nothing but black.

<img width="342" height="634" alt="image" src="https://github.com/user-attachments/assets/de5200cf-7870-4c2b-ac73-418fd8e7b672" />

> [!WARNING]
> Be careful placing Post-processing Volumes in places where the player can easily enter as you can easily leave them blind while in the area, especially to those who wander in further.
> 
> If you're doing this on a room-to-room basis, you can simply disable the Post-processing Volume when they enter the area, leaving the player able to see while those on the outside cannot.

## Using Shaders
Similar to blocking and although not ideal for performance, you can use a shader to block the view from the outside or inside, depending on the shader. This effect is great if viewed from far away, but can easily be penetrated through if not done correctly.

[Unity_qiVwbCdUIG.webm](https://github.com/user-attachments/assets/7b689b26-3ea0-4dd8-851c-a8890c0dd367)

One shader you could use is s-ilent's [Volumetric Fog and Fake Lights](https://s-ilent.booth.pm/items/2552465) where you can place a *really thick* black mist on the outside, like the example above. This is only effective for those looking from the outside.

Here are the settings used to make it:
<br><img width="458" height="520" alt="image" src="https://github.com/user-attachments/assets/2f764720-b8b2-4db0-bb02-2b61761ab49d" />

## Using Canvas
Using Udon, you can track the both the player's vision and camera through `VRCCameraSettings`: `ScreenCamera` for vision (will be stereo in VR), and `PhotoCamera` for the camera. This method works best for Quest and macOS since Post-processing is not available in those versions.

Using this info, you can place a canvas on the camera and block their view with a black square on their view and make sure the canvas is large enough to cover the screen.

Alternatively, if you can somehow grab the camera object itself, you can attach the canvas to that instead.

> [!WARNING]
> Constantly tracking the camera can be expensive if you use `Update()` as the function is expensive to use in Udon, so be careful. Too low of an update can end up with an opportunity for peeking.
> 
> The camera can also mask out specific layers. One downside to this is that the canvas can be seen right infront of the camera.

### Example UdonSharp Snippet
Using `Update()`, you can track the position of both of the cameras, and use that to track objects using collision.
Note this code is no way efficient in it's use and only demonstrating that it is possible.

- The all the `Collider`s involved in this system should be placed in a unique layer so it doesn't interact with the world.
- The canvases should also be large enough to cover the entire camera.
- This will fail if any `ViewProtectionZone`'s `Collider`s overlap and the player decides to move in-between them.

**Tracker**
<br>Both `screenCollider` and `photoCollider` should have a `RigidBody` with `isKinematic` set to `true`.
```csharp
// From vrc-shared-spaces by fiaKaiera
// https://github.com/fiaKaiera/vrc-shared-spaces (MIT license)

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class ViewProtectionTracker : UdonSharpBehaviour {

   public UnityEngine.UI.Canvas screenCanvas;
   public Collider screenCollider;
   [Space]
   public UnityEngine.UI.Canvas photoCanvas;
   public Collider photoCollider;

   void Update() {
      UpdateCamera(VRCCameraSettings.ScreenCamera, screenCollider);
      UpdateCamera(VRCCameraSettings.PhotoCamera, photoCollider);
   }

   void UpdateCamera(VRCCameraSettings camera, Collider cameraCollider)
   {
      cameraCollider.SetActive(camera.Active);
      if (camera.Active)
         cameraCollider.transform.SetPostitionAndRotation(camera.Position, camera.Rotation);
   }

}
```

**Vision Zones**
```csharp
// From vrc-shared-spaces by fiaKaiera
// https://github.com/fiaKaiera/vrc-shared-spaces (MIT license)

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class ViewProtectionZone : UdonSharpBehaviour {

   [SerializeField] ViewProtectionTracker tracker;

   void OnTriggerEnter(Collider collider)
   {
      TriggerCanvas(collider, tracker.screenCollider, tracker.screenCanvas, true);
      TriggerCanvas(collider, tracker.photoCollider, tracker.photoCanvas, true);
   }

   void OnTriggerExit(Collider collider)
   {
      TriggerCanvas(collider, tracker.screenCollider, tracker.screenCanvas, false);
      TriggerCanvas(collider, tracker.photoCollider, tracker.photoCanvas, false);
   }

   void TriggerCanvas(Collider currentCollider, Collider trackerCollider, UnityEngine.UI.Canvas trackerCanvas, bool value)
   {
      if (currentCollider == tracker.screenCollider)
         tracker.screenCanvas.gameObject.SetActive(value);
   }

}
```