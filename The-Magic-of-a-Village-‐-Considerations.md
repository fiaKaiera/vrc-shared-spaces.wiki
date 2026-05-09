> Even so, you're still making a VRChat world.
> <br>*...and yet with a purpose.*

# Privacy is important
Since you're creating a world that caters to multiple people, moreso living together in one world, it is important to respect users privacy. There are a couple of ways for a world creator to tailor that, though all of these can be optionally done.

## Access Prevention
The easiest of the options. You only have to prevent anyone from entering a specific area unless they fullfil conditions.

This is as easy as disabling a door with a synced "lock" button. It may be better to have the lock be accessed only by those who are specified to use it, or to set the instance to already be locked when it starts.

There are also creators who have done it before. Searching "[VRChat door lock](https://www.google.com/search?q=vrchat+door+lock)" should give you decent results. Kaiera has their own [door system](https://github.com/fiaKaiera/vpm-listing/blob/main/Packages/net.fiakaiera.door) as well should you want a realistic-ish door.

However, access prevention ends up not being as effective if you set your rooms too close to each other, allowing other people to overhear each other or when other players pass their camera over into the room. You can manage that with [Audio / Voice Zones](#audio--voice-zones), [Visibility Zones](#visibility-zones), or [Anti-peeking](#anti-peeking).

## Audio / Voice Zones
In Udon, you can manipulate how a user sounds through [Player Audio](https://creators.vrchat.com/worlds/udon/players/player-audio). This solves users trying to overhear any voice inside private areas. You can also manipulate avatar audio this way, so you can mute them inside of private areas.

One robust solution to this is Guribo's [UdonVoiceUtils](https://github.com/Guribo/UdonVoiceUtils). For example, in [Hop Cat Hometown](https://vrchat.com/home/world/wrld_93be5aca-680d-425f-aca3-4486b624a9ef)'s private version, it's used to mute or lessen player voices or avatar sounds inside specific areas, and even as part of a phone calling system.

## Visibility Zones
Visibility Zones dictate what is visible or not depending on where the player is. If they are in the visibility zone, they can see what's inside and hidden when they are outside. This mostly matters to the local player, not to others in the instance, as visibility doesn't really affect whether others are in an area or not.

> [!WARNING]
> Be careful when disabling synced objects, especially pickups, as players can bring pickups outside areas.
> Some Udon prefabs need to run in the background or desync when disabled to be then enabled later.
> For pickups, you can make players drop and reset pickups when they exit a visibility zone

In Udon, this is as simple as using a trigger collider and enabling or disabling objects depending on whether they enter or exit an area.

This is also good to do for performance in general, as even having static objects active can have a performance cost.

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

## Anti-peeking
Anti-peeking is a prevention from players or cameras looking inside areas where they are not supposed to.

This is useful for situations where rooms are close to each other, or where one can peek at far away players by exploiting "the void".

For puzzle makers, this is a good solution to prevent others from trying to gain the system by looking what's outside.