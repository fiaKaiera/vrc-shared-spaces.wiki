> Because it's not just avatars lagging you over,
> *especially* for a world made for many.

# Optimization is *very* important
When creating a world as a shared space, it's expected that the world size to be big, expecting for many to not have as much performance. However, there are plenty of ways to make a world beautiful and yet performant for containing several people.

This page doesn't go in-depth on optimization, as many have discussed this before. In Furality, there are several talks already that have been done with this in mind. You can find all of them in the [main README for this repo](https://github.com/fiaKaiera/vrc-shared-spaces/blob/main/README.md). Try to do your own research and techniques as well to figure out what is the best for you.

## Example: Hop Cat Hometown
<img height="300" alt="image" src="https://github.com/user-attachments/assets/0e3717e6-b624-486c-a498-8bd9a211a257" />

Hop Cat Hometown is one of those shared spaces made by fiaKaiera for their friends. A stripped down [public version can be found here](https://vrchat.com/home/world/wrld_93be5aca-680d-425f-aca3-4486b624a9ef/info), removing the interiors for the sake of privacy.

As of May 10, the Hop Cat Hometown contains the following:
- Island span of 300m² (floating islands included)
- Homes for 19 residents (some complete, some incomplete)
  - Contains a video player
  - Has a lock function
  - Has toggleable curtains
  - Has unique items per home
- Special guest houses
- Accomodations
  - Café
  - Arcade, with a tennis area
  - A race track, toggleable, found north of the Hopcat Sapling (East) teleport point
  - "Game Show" area
  - History area
- Movement options
  - OpenFlight
  - Gliders
  - Teleport Points
  - Ziplines
- Spatial sound in some locations
- Smartphone system
- Food area
- Several minor things

Although there is a lot to this world, the world size is only `87.93 MB` as of May 10.
<br>The world is built to have fiaKaiera having a performance constantly above 60 FPS in VR solo. (above 72FPS in enclosed interiors)
<br>This world is a somewhat aggressive example of optimization in performance and network efficiency.

### Techniques Used
The following techniques are used:
- **Occlusion culling**
  - Easy to do, static geometry is hidden based on your position and view of the camera
  - Some places deliberately hide geometry behind objects so they do not render, such as areas behind homes or the floating islands covered by the mountain
  - You can easily do this in Unity's occlusion tab

- **Loading areas**
  - Many of the areas of the island have different loading zones. One obvious example is in the history area, under the stairs by the Hopcat Sapling (East) teleport point
  - Many items are disabled this way to make way for performance, saving in both processing and performance costs
  - This is done with Udon triggers that disable objects whenever the local player enters or exits a Box or Sphere collider

- **Toggleable items**
  - Most synced pickups and Udon-related objects that are rarely used are replaced with static variants. Though it requires interaction to turn it back into a pickup, this saves pickups from constantly syncing or updating even when idle, with the static variants being able to unload when outside their loading zone
  - There's two copies of an object: a static non-moving version and the actual object. The actual object is disabled until any user interacts with the static version, which will swap it with the actual object

- **Distance-based Update Rate**
  - Depending on the distance of the local player some Udon scripts update higher or lower depending if they are close to an object or not, such as doors
  - This is just an Udon script that calls an alternative `Update()` function on certain objects using `SendCustomEventDelayedSeconds()` with the interval dictated by the local player's position

- **Lighter shaders**
  - Most of the materials are simply s-ilent's [Filamented](https://gitlab.com/s-ilent/filamented). It is compatible with [VRC Light Volumes](https://github.com/REDSIM/VRCLightVolumes), which can be used for lighting around the whole island rather than using realtime lights
  - For glowing in object lighting s-ilent's [Fake Lights](https://gitlab.com/s-ilent/fake-lights) are used

- **Light baking**
  - Having baked lights rather than realtime lights is simply way better for performance
  - [VRC Light Volumes](https://github.com/REDSIM/VRCLightVolumes) is a good way for having better lighting interact with avatars without resorting to real-time lights

- **Shadow removal**
  - To save on draw calls, most minor items do not bring out shadows to save on re-draws
  - This is done by simply disabling shadows within an object's Mesh Renderer/Skinned Mesh Renderer

- **Level of Detail (LOD)**
  - The farther you go, the lower the poly-count of an object is
  - Importantly, transparent materials are swapped with opaque ones to prevent overdraw

- **GPU instancing on materials**
  - An alternative to static batching, this allows you to put multiple copies of the same model in bulk without adding a lot more draw calls
  - This is enabled through any material's shader properties, though the objects cannot be Lightmap Static

- **Aggressive Texture Compression**
  - As people tend not to zoom in close on details, you don't really need high definition everywhere. Many textures are compressed into atlasses that are less than 1024x1024, even forgoing using normal maps in places most do not notice
  - This is more aggressively done in the Unity property tab on a texture, to even have textures sized down to 64x64 or 32x32, as most of the time they are viewed from a decent distance away

- **Sound Compression / Mono Sound**
  - Mono is done on spacial audio and some short interactive sounds, like lights flickering or interacting using the smartphone.
  - This is adjusted only to the point where the quality is not noticeable that it is lowered

- **Unified Font**
  - A highly-specific filesize-saving measure and for consistency. Within the world, all instances of any Text or TMP_Text component use [Noto Sans Japanese](https://fonts.google.com/noto/specimen/Noto+Sans+JP)
  - If not managed well, multi-language fonts can be large, especially compiled as a text atlas for TextMeshPro