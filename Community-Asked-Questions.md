# Pre-event Questions
> **Q: You got some information wrong!**

**A:** Contact me on [Bluesky](https://bsky.app/profile/kaiera.furria.net) and I'll update the info accordingly!

---

> **Q: What instance types support shared instances?**

**A:** Shared instances support [most instance types](https://github.com/fiaKaiera/vrc-shared-spaces/wiki/Getting-Inside-%E2%80%90-As-Host#instance-types): Invite, Friends, Group and Public. Invite in particular requires it to be an unlocked link. The world you choose does not matter.

---

> **Q: Do you need VRC+ for shared instances?**

**A:** No. [You do not need VRC+ to host a shared instance.](https://github.com/fiaKaiera/vrc-shared-spaces/wiki/Getting-Inside-%E2%80%90-As-Host#hosting-an-instance) It's recommended to have Group instances to limit who can get inside or out, but this requires VRC+.

---

> **Q: What worlds did you use in the teaser video / presentation?**

**A:** All of them are listed on the repository [README](https://github.com/fiaKaiera/vrc-shared-spaces/blob/main/README.md)!

---

> **Q: What avatars are shown in the teaser video / presentation?**

**A:** All of them are listed on the repository [README](https://github.com/fiaKaiera/vrc-shared-spaces/blob/main/README.md)!

# Post-event Questions
> **Q: What's the max players you reccomend for a comfy lag free shared home?** (Prince Wabisuke)

**A:** An ideal size should be around 5 or 6 people. Just in general for worlds really, but it's always up to how you do your world, and the avatars that inhabit it will make the most impact.

---

> **Q: How many people can you have max in your shared world?** (Blaze1902)

**A:** 
If it's [Hop Cat Hometown](https://vrchat.com/home/world/wrld_93be5aca-680d-425f-aca3-4486b624a9ef) there's 25 plots of land, but I can always expand. But if it's in general, the sky is the limit. You can make a grand hotel with individual rooms, but you will always be limited by VRChat's instance player limit, which is currently at 70-80.

---

> **Q: Any tips for a world creator?** (Reno the Avali)

**A:** Remember to not break away from your intention and learn stuff around it.

- If it's a cozy home, learn about Feng Shui for getting down comfort in the right places.
- If it's a big city, learn about loading zones, since it's useless to have something loaded when you're too far away.
- If it's a game, remember about game feel and make it actually fun for you as well. If you drop your pistol while in a zombie attack, it doesn't feel good isn't it?

At the end of the day learn what suits you best. You could also learn from real life too and you can carry that into VR.

---

> **Q: Any tips for someone that hasn't got into world creation just yet? Like, a complete beginner a.k.a. me.** (Zinkrofin)

Don't look at everything when you're given a tool. In this case, Unity and/or Blender. It will overwhelm you very fast otherwise.

Take your time to see what everything does, and experiment. This is how I learned Godot when I was learning it for game dev, looking at what each window does.

You don't need to learn programming or Udon to make a world, that's why I provided the prefab to make it easier for everyone. But if you want to take it further then prepare to learn a bit of logic for Udon.

---

> **Q: When setting spawns for specific friends is it better to spawn them inside their home or outside or is it the preference of the friend?** (mercilago)

**A:** To be honest, it's preference.

If you plan to do no interiors, then you can put them at the doorstep. This is how it is in the Public version of [Hop Cat Hometown](https://vrchat.com/home/world/wrld_93be5aca-680d-425f-aca3-4486b624a9ef).

I think it's easily agreed by many to start inside. It just feels natural when putting on your headset being in your room, compared to having the feeling of "going home again after going home".

---

> **Q: With a named spawn is there any delay, like they load at normal spawn and then move to the named spawn or is it instant?** (Glitchy)

**A:** If you teleport people right away, it will outright won't work. It's best do give [a leeway of 1/10th of a second before teleporting them](https://github.com/fiaKaiera/vrc-shared-spaces/wiki/The-Magic-of-a-Village-%E2%80%90-How-It-Works#how-it-works).

However, it's expected to be jarring. So try to mitigate this if you can, such as sending them to a blank room or with a starting fade with a bit of delay.

---

> **Q: Is there a way to make it so there's a portal in the hub that links to their activities? i.e. Prison Escape, Audience Anarchy. etc.** (Midnight Spark)

**A:** Yes, VRChat provides you a way to plop down portals using `VRC_Portal`. I'm pretty sure you've seen them in other worlds too.

However, by default the portal will lead to a Public instance, unless the world it leads to is a Private world, which will lead to an Invite instance. If you want to prevent people from accidentally entering them, you can remove the collider of the portal. The only way to interact with it without a collider is selecting it like a player with the quick menu open, make a new instance and placing a portal down for others to enter.

This is how I navigated the formerly recent [Venture into the (Un)known](https://wiki.vrchat.com/wiki/Community:Venture_into_the_(Un)known) event with friends without entering Public.

---

> **Q:**  When you have a world like for example your town world, a.k.a. a normal world from the community, is it possible to get that running somehow as well? Or are unity files needed for living in different houses? (Crieft_241)

**A:** Okay I re-read this a couple of times now but I think I get it.... maybe?

If the world is from the community and you want to set it your own shared space, it's up to the world creator to set the systems up for you to be able to set a spawn for your own home.

However, if it's a project that's shared that's coming from the community, like buying a template world ([WispyWoo](https://wispywoo.gumroad.com)'s, [Lura](https://lura.booth.pm)'s, [same0609](https://same0609.booth.pm)'s, or [wakaの店](https://waka123.booth.pm/)'s works for example) you need to add the system yourself. There's my the prefab in the docs to make it easy for you.

---

> **Q: What made you figure this out for your world?** (SparKy)

**A:** I wanted to hang out with friends before we world hop as usual, and a town sounds cool having their own place to relax before we gather.

So I decided to find out how to teleport friends ahead of time and using their display names sound perfect for it. After that, I found out the `vrchat:\\` protocol naturally because I got curious how the browser launches VRChat and started experimenting around and realized this would be useful if it can be done on other platforms and thus the months of experimenting began and I suggested the panel from there.

---

> **Q: Any shader recommendations to make it smooth for everyone? And what shaders do you use for your world Hop Cat Hometown?** (Willow)

**A:** Literally any shader that doesn't have much effects in it that eats up your processing. (refractions, aberrations, any fancy stuff)

The shaders I use and a good basic shader in-general would be s-ilent's Filamented and Clear Water 3, available on the [README](https://github.com/fiaKaiera/vrc-shared-spaces). As it's simple and similar to the default Unity materials and has support for PBR, Bakery and VRC Light Volumes.

---

> **Q: How does it work for someone using Steam link/air link to launch VRChat and not directly on steam through the earlier mentioned link?** (Blaze1902)

**A:** On Steam, you can set alternative VRChat shortcuts with "Include in VR library" in their settings. Then it will appear in your VR library for you to launch from there.

---

> **Q: Is there any performance draw for the no peeking areas, it would be useful for admin rooms in event worlds but I have to keep it minimal on the performance draw (also the named spawn for me would be used for a cam bot so no jarring cause no actual user)** (Glitchy)

**A: There shouldn't be. As the no-peeking areas are essentially Post-Processing Volumes. It shouldn't affect it unless any camera enters it (VRC camera and your view).

It's good practice is to disable objects if they are too far away anyway if you want to squeeze that performance as even static object can still affect performance. The camera can only travel 15m from the player and 150m if they're using the dolly.

You can also simply disable the post-processing volumes locally if it detects you or your cam bot specifically if you can do that through Udon. Alternatively, disabling them using triggers as well for people entering an area.

[Other ways of obscuring a location are also available in the wiki if you want alternatives.](https://github.com/fiaKaiera/vrc-shared-spaces/wiki/The-Magic-of-a-Village-%E2%80%90-Privacy#anti-peeking)**

---

> **Q: Do you have any zen world recommendations?** (HRudyPlayZ)

**A: ** Like calm relaxing worlds? Gosh a lot of them are Japanese and would take some time to find them in my hopping history again.

If you're on Instagram, Twitter or Bluesky, you should search for VR world photographers like Bradlee101 or Neomance to name a few. They take really nice photos to find a vibe for.

These might tickle your fancy though from my recent adventures. Hope it suffices.
- 
- 
- 

---

> **Q: ** ()

**A: **

---

> **Q: ** ()

**A: **

---

> **Q: ** ()

**A: **

---

> **Q: ** ()

**A: **